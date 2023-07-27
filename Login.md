## 📌 주요 기능

### ✔로그인
* JWT를 활용한 인증 인가
* Access Token을 전역변수로 관리
* 리액트에서 AccessToken을 전역변수로 관리하면 새로고침시 상태값이 사라지기 때문에 
 RefreshToken을 HTTPONLY옵션과 SECURE옵션을 줘서 쿠키에 담아 AccessToken재발급 용도로 사용
### Code
액세스 토큰과 selector를 사용해서 로그인 상태 체크
  ```typescript
export const loginStateSelector = selector<boolean>({
  key: 'loginStateSelector',
  get: ({ get }) => !!get(accessTokenAtom),
});
  ```


<details>
  <summary>App.tsx</summary>

  ```typescript
interface ResultData {
  accessToken: string;
}

function App() {
  const { logoutHandler } = useLogout();
  const setAccessToken = useSetRecoilState(accessTokenAtom);
  const [isCheckLoginState, setIsCheckLoginState] = useState(false);
  const { responseData, sendRequest, isLoading } = useHttpRequest<ResultData>();
//새로운 액세스 토큰 발급
  const sendRefreshToken = async () => {
    await sendRequest({ url: `${REGENERATION_REFRESH_API_PATH}`, withcredential: true });
  };

  useEffect(() => {
    sendRefreshToken();

    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  useEffect(() => {
    if (!responseData) return;
    if (responseData.isSuccess) {
      setAccessToken(responseData.result.accessToken);
    } else {
      logoutHandler();
    }
    setIsCheckLoginState(true);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [responseData]);
//AuthCheck 컴포넌트에 가기 전에 로그인 상태 체크를 확인
  if (isLoading || !isCheckLoginState) {
    return <Loading />;
  }

  return <Outlet />;
}

export default App;

  ```
</details>

<details>
  <summary>router.tsx</summary>

  ```typescript
const Hosting = lazy(() => import('../pages/Hosting'));
const HostingManage = lazy(() => import('../pages/HostingManage'));
const Main = lazy(() => import('../pages/Main'));
const Detail = lazy(() => import('../pages/detail'));
const Accommodation = lazy(() => import('../pages/Accommodation'));
const NotFound = lazy(() => import('../pages/404'));
const CheckReservation = lazy(() => import('../pages/CheckReservation'));
const SocialAddInfo = lazy(() => import('../pages/SocialAddInfo'));
const CheckReservationDetail = lazy(() => import('../pages/CheckReservationDetail'));
const WishList = lazy(() => import('../pages/WishList'));
const Account = lazy(() => import('../pages/Account'));
const UserProfile = lazy(() => import('../pages/UserProfile'));
const CheckNonMember = lazy(() => import('../pages/CheckNonMember'));
const NonMemberReservationDetail = lazy(() => import('../pages/NonMemberReservationDetail'));
const NoneMemberMobileOrderComplete = lazy(() => import('../pages/NoneMemberMobileOrderComplete'));
const MemberMobileOrderComplete = lazy(() => import('../pages/MemberMobileOrderComplete'));

const onlyLogin = 'ONLY_LOGIN';
const onlyLogout = 'ONLY_LOGOUT';

const router = createBrowserRouter([
  {
    path: '/',
    element: <App />,
    errorElement: (
      <Suspense fallback={<Loading />}>
        <NotFound />
      </Suspense>
    ),
    children: [
      {
        path: '',
        element: (
          <Suspense fallback={<Loading />}>
            <AuthCheck option={null}>
              <Main />
            </AuthCheck>
          </Suspense>
        ),
      },
......여러 페이지들
  ```
</details>


<details>
  <summary>AuthCheck.tsx(사용자의 로그인 상태에 따른 페이지 접근 권한)</summary>

  ```typescript
interface AuthCheckProps {
  option: string | null;
  children: React.ReactNode;
}

const AuthCheck: React.FC<AuthCheckProps> = ({ children, option }) => {
  const isLoggedIn = useRecoilValue(loginStateSelector);
  const currentLocation = useLocation();

  if (option === 'ONLY_LOGIN' && !isLoggedIn) {
    return (
      <Navigate
        to={`/?redirect_url=${encodeURIComponent(currentLocation.pathname)}`}
        replace
        state={{ redirectedFrom: currentLocation }}
      />
    );
  }

  if (option === 'ONLY_LOGOUT' && isLoggedIn) {
    return <Navigate to={'/'} replace />;
  }

  return <>{children}</>;
};

export default AuthCheck;

  ```
</details>


<details>
  <summary>LoginModal.tsx</summary>

  ```typescript
interface ResultData {
  accessToken: string;
  nickname: string;
  profileImage: string;
  userId: string;
}

interface RefreshResultData {
  accessToken: string;
}

interface LoginModalProps {
  isToReservationCheck?: boolean;
  redirectPath?: string;
}

//토큰 만료시간 설정
const JWT_EXPIRY_TIME = 30 * 60 * 1000;

export default function LoginModal({ isToReservationCheck, redirectPath }: LoginModalProps) {
  const { isLoading, responseData, sendRequest, errorMessage } = useHttpRequest<ResultData>();
  const { responseData: getAccessTokenResponse, sendRequest: getAccessTokenRequest } =
    useHttpRequest<RefreshResultData>();
  const [isError, setError] = useState(true);
  const location = useLocation();
  const navigation = useNavigate();
  const emailRef = useRef<HTMLInputElement>(null);
  const passwordRef = useRef<HTMLInputElement>(null);
  const [isLoginModalOpen, setIsLoginModalOpen] = useRecoilState(loginModalAtom);
  const setIsIdFindModalOpen = useSetRecoilState(idFindModalAtom);
  const setIsPasswordFindModalOpen = useSetRecoilState(passwordFindModalAtom);
  const setIsJoinModalOpen = useSetRecoilState(joinModalAtom);
  const setAccessToken = useSetRecoilState(accessTokenAtom);
  const setUserNickname = useSetRecoilState(nicknameAtom);
  const setUserProfileImage = useSetRecoilState(profileImageAtom);
  const setUserId = useSetRecoilState(userIdAtom);
  const { logoutHandler } = useLogout();

  const handleLoginButtonClick = async () => {
    setError(true);
    const emailValue = emailRef.current?.value;
    const passwordValue = passwordRef.current?.value;
    await sendRequest({
      url: `${LOGIN_API_PATH}`,
      body: { username: emailValue, password: passwordValue },
      method: 'POST',
      withcredential: true,
    });
  };

  const submitHandler = (e: KeyboardEvent<HTMLDivElement>) => {
    if (e.key !== 'Enter') return;

    handleLoginButtonClick();
  };
//리프레쉬 토큰으로 새로운 액세스 토큰 발급 요청
  const onSilentRefresh = async () => {
    await getAccessTokenRequest({ url: `${REGENERATION_REFRESH_API_PATH}`, withcredential: true });
  };
//액세스 토큰 만료 1분전 요청하기 위한 타임 세팅
  const accessTokenTimeSetting = () => {
    setTimeout(onSilentRefresh, JWT_EXPIRY_TIME - 60000);
  };

  useEffect(() => {
    if (!getAccessTokenResponse) return;

    if (getAccessTokenResponse.isSuccess) {
      setAccessToken(getAccessTokenResponse.result.accessToken);
      accessTokenTimeSetting();
    } else {
      logoutHandler();
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [getAccessTokenResponse]);
  useEffect(() => {
    if (!responseData) return;

    if (responseData?.isSuccess) {
      setAccessToken(responseData.result.accessToken);
      accessTokenTimeSetting();
      localStorage.setItem('nickname', responseData.result.nickname ? JSON.stringify(responseData.result.nickname) : '');
      localStorage.setItem('profileImage', responseData.result.profileImage ? JSON.stringify(responseData.result.profileImage) : '');
      localStorage.setItem('userId', responseData.result.userId ? JSON.stringify(responseData.result.userId) : '');
      setUserProfileImage(responseData.result.profileImage || '/images/basicProfile.jpg');
      setUserNickname(responseData.result.nickname || '');
      setUserId(responseData.result.userId);
      setIsLoginModalOpen(false);
//
      window.history.replaceState(null, '', '/');
      navigation(location?.state?.redirectedFrom?.pathname || redirectPath || '/');
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [responseData]);
  ```
</details>

