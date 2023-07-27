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

### ✔ 소셜 로그인(네이버, 구글)

* OAUTH2.0
* Resource Server에서 정보를 받고 추가 정보를 받음(닉네임,휴대폰)

### Code

<details>
  <summary>{SOCIAL}Login.tsx</summary>

  ```typescript
//구글 소셜 
export default function GoogleSocialLogin() {
  const login = () => {
    window.location.href = `${API_URL}${GOOGLE_SOCIAL_LOGOIN_PATH}`;
  };

  return <SocialButton onClick={login} containerColor="#F4F4F4" icon={FcGoogle} label="구글 로그인" />;
}

//네이버 소셜
export default function NaverLogin() {
  const naverButtonClickHandler = () => {
    window.location.href = `${API_URL}${NAVER_SOCIAL_LOGOIN_PATH}`;
  };
  return (
    <>
      {/* <div ref={naverRef} style={{ display: 'none' }} id="naverIdLogin"></div> */}
      <SocialButton
        onClick={naverButtonClickHandler}
        iconColor="#FFFFFF"
        containerColor="#17B75E"
        icon={SiNaver}
        label="네이버 로그인"
      />
    </>
  );
}

  ```
</details>

<details>
  <summary>SocialAddInfoMain.tsx</summary>

  ```typescript
interface IResultData {
  accessToken: string;
}

export default function SocialAddInfoMain() {
  const [searchParams] = useSearchParams();
  const navigation = useNavigate();
  const { isLoading, responseData, sendRequest } = useHttpRequest<IResultData>();
  const [isPhoneValid, setIsPhoneValid] = useState(false);
  const [isNicknameValid, setIsNicknameValid] = useState(false);
  const [nicknameValue, setNicknameValue] = useRecoilState(nicknameValueAtom);
  const [phoneValue, setPhoneValue] = useRecoilState(phoneValueAtom);
  const setAccessToken = useSetRecoilState(accessTokenAtom);
  const isValid = isNicknameValid && isPhoneValid;

  const getNicknameValid = (valid: boolean) => {
    setIsNicknameValid(valid);
  };

  const getPhoneValid = (valid: boolean) => {
    setIsPhoneValid(valid);
  };

  const handleSubmitUserInfo = async () => {
    const userId = searchParams.get('user_id');
    if (userId) {
      await sendRequest({
        url: `${SOCIAL_ADDITIONAL_INFO_API_PATH}`,
        body: { id: userId, nickname: nicknameValue, phoneNumber: phoneValue },
        method: 'POST',
      });
    }
  };

  const initialState = () => {
    setNicknameValue('');
    setPhoneValue('');
  };

  useEffect(() => {
    if (!responseData) return;

    if (responseData.isSuccess) {
      initialState();
      setAccessToken(responseData.result.accessToken);
      navigation('/');
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [responseData]);

  ```
</details>


### ✔ Id찾기

* 휴대폰을 통한 ID찾기
### Code
<details>
  <summary>IdFindModal.tsx</summary>

  ```typescript
interface IEmailData {
  email: string;
}

export default function IdFindModal() {
  const [phoneValue, setPhoneValue] = useState('');
  const [codeValue, setCodeValue] = useState('');
  const {
    codeNumberError,
    codeNumberErrorMessage,
    handleSubmitConfirmNumber,
    handleValidityPhone,
    isPhoneOk,
    phoneError,
    phoneErrorMessage,
    sendCodeNumberButtonText,
    initialState: hookStateInitial,
  } = usePhoneCertification({ phoneValue, codeValue, isUser: true });
  const { responseData: emailResponseData, sendRequest: emailSendRequest } = useHttpRequest<IEmailData>();

  const [isIdFindModalOpen, setIsIdFindModalOpen] = useRecoilState(idFindModalAtom);
  const [getEmailValue, setGetEmailValue] = useState('');
  const [isOkay, setIsOkay] = useState(false);

  const onPhoneValueChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { value } = e.target;
    setPhoneValue(value);
  };

  const onCodeValueChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { value } = e.target;
    setCodeValue(value);
  };

  const handleSendConfrimNumber = async () => {
    handleValidityPhone();
  };

  const getEmailValueHandler = async () => {
    const isCodeOk = handleSubmitConfirmNumber();
    if (!isCodeOk) return;
    await emailSendRequest({ url: `${FIND_EMAIL_API_PATH}?phoneNumber=${phoneValue}` });
  };

  const initialState = () => {
    setPhoneValue('');
    setCodeValue('');
    hookStateInitial();
  };

  useEffect(() => {
    if (!emailResponseData) return;

    if (emailResponseData.isSuccess) {
      setGetEmailValue(emailResponseData.result.email);
      setIsOkay(true);
    }
  }, [emailResponseData]);

  ```
</details>


### ✔ 비번 재설정

* 휴대폰을 통한 비밀번호 재설정
### Code

<details>
  <summary>PasswordFindModal.tsx</summary>

  ```typescript
export default function PasswordFindModal() {
  const [phoneValue, setPhoneValue] = useState('');
  const [codeValue, setCodeValue] = useState('');

  const {
    codeNumberError,
    codeNumberErrorMessage,
    isPhoneOk,
    handleSubmitConfirmNumber,
    handleValidityPhone,
    phoneError,
    phoneErrorMessage,
    sendCodeNumberButtonText,
    initialState: hookStateInitial,
  } = usePhoneCertification({ phoneValue, codeValue, isUser: true });
  const { responseData: resetPWDResponseData, sendRequest: resetPWDSendRequest } = useHttpRequest();

  const [isPasswordValid, setIsPasswordValid] = useState(false);
  const [isConfirmPasswordValid, setIsConfirmPasswordValid] = useState(false);

  const [isPasswordFindModalOpen, setIsPasswordFindModalOpen] = useRecoilState(passwordFindModalAtom);
  const [passwordValue, setPasswordValue] = useRecoilState(passwordValueAtom);
  const [confirmPasswordValue, setConfirmPasswordValue] = useRecoilState(confirmPasswordValueAtom);

  const isValid = isPasswordValid && isConfirmPasswordValid;

  const onPhoneValueChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { value } = e.target;
    setPhoneValue(value);
  };

  const onCodeValueChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { value } = e.target;
    setCodeValue(value);
  };

  const handleGetPasswordValid = (valid: boolean) => {
    setIsPasswordValid(valid);
  };

  const handleGetConfirmPasswordValid = (valid: boolean) => {
    setIsConfirmPasswordValid(valid);
  };

  const handleSendConfrimNumber = () => {
    handleValidityPhone();
  };

  const handleClickConfirmButton = async () => {
    const isValueOk = handleSubmitConfirmNumber();
    if (!isValueOk) return;
    if (!isValid) return;

    await resetPWDSendRequest({
      url: RESET_PASSWORD_API_PATH,
      method: 'PATCH',
      body: { phoneNumber: phoneValue, password: passwordValue },
    });
  };

  const initialState = () => {
    setIsPasswordValid(false);
    setIsConfirmPasswordValid(false);
    setPhoneValue('');
    setCodeValue('');
    hookStateInitial();
    setPasswordValue('');
    setConfirmPasswordValue('');
  };

  useEffect(() => {
    if (!resetPWDResponseData) return;

    if (resetPWDResponseData.isSuccess) {
      setIsPasswordFindModalOpen(false);
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [resetPWDResponseData]);

  ```
</details>




