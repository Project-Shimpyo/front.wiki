## 📌 주요 기능

### ✔해당 숙소 세부 조회
* 숙소 등록 페이지를 통해 만들어진 숙소 세부 조회
* 숙소에 대한 리뷰들 조회
* 숙소에 대한 리뷰들 목록의 끝에 도달했을 때 Intersection Observer을 이용해 새로운 리뷰 목록 페이지를 요청하여 무한 스크롤 구현

<details>
  <summary>detail.tsx</summary>

  ```typescript

import useHttpRequest from '../hooks/useHttpRequest';

export default function Detail() {
  const { houseId } = useParams()

//디테일 페이지 데이터 요청
  const { responseData, sendRequest} = useHttpRequest();

  useEffect(() => {
    sendRequest({ url: `${DETAIL_PAGE_API_PATH}/${houseId}` })
  }, [])


//리뷰 목록 데이터 요
const [nextReview, setNextReview] = useState(true)
  const [page, setPage] = useState(0);
    const { responseData: reviewResponseData, sendRequest: reviewSendRequest, errorMessage: ReviewErrorMessage, isLoading: reviewIsLoading } = useHttpRequest();

useEffect(() => {
    if (nextReview) reviewSendRequest({ url: `${DETAIL_PAGE_REVIEWS_API_PATH}/${houseId}?page=${page}` })
  }, [page])

//새로운 리뷰 목록 페이지를 요청
 useEffect(() => {

    const handleIntersection = (entries: IntersectionObserverEntry[]) => {
      const entry = entries[0];
      if (entry.isIntersecting && nextReview) {
        setPage((prevPage) => prevPage + 1);
      }
    };

    const observer = new IntersectionObserver(
      handleIntersection,
      {
        root: null,
        rootMargin: '0px',
        threshold: 0.1,
      });

    if (observerRef.current) {
      observer.observe(observerRef.current);
    }

    return () => {
      if (observerRef.current) {
        observer.unobserve(observerRef.current);
      }
    };
  }, [nextReview]);
}
  ```
</details>

### ✔해당 숙소 예약 가능 여부 확인
* 해당 숙소에서의 룸, 일정이 결정되었을 때 백엔드로 예약이 가능한지 확인 요청

<details>
  <summary>NewSideBox.tsx</summary>

  ```typescript

import useHttpRequest from '../hooks/useHttpRequest';

interface NewSideBoxProps {
  houseName: string;
  houseId: string;
  setAlertOpen: Dispatch<SetStateAction<boolean>>;
  setAlertMessage: Dispatch<SetStateAction<string>>;
}

export default function NewSideBox({ houseName, houseId, setAlertOpen, setAlertMessage }: NewSideBoxProps) {
  const { responseData:soldOutResponseData, sendRequest:soldOutSendRequest, errorMessage, isLoading } = useHttpRequest();
  const [soldoutData, setSoldOutData] = useState<any>(null);
  const [soldoutCheck, setSoldOutCheck] = useState(false);

//예약 가능 확인 요청
  useEffect(()=> {
 if(firstPickedDate === '' || secondPickedDate === '' || room === null) {
  if(soldoutData !== null) {
    setSoldOutData(null)
    setSoldOutCheck(false)
  } else {
    return
  }
 }
 else {
  soldOutSendRequest({ 
    url: `${DETAIL_PAGE_API_PATH}/${houseId}`,
    method:"POST",
    body:{
      checkin:moment(firstPickedDate).format('YYYY-MM-DDTHH:mm:ss'),
      checkout:moment(secondPickedDate).format('YYYY-MM-DDTHH:mm:ss')
    }
  })
 }
  }, [firstPickedDate, secondPickedDate, room])


  ```
</details>

### ✔해당 숙소 예약 및 결제
* 포트원 라이브러리를 이용해 KG이니시스, KAKAO Pay를 이용한 결제 가능
* 회원 결제, 비회원 결제 구분
* 결제 이후 백엔드로 데이터를 보내 결제 검증
* 테스트 결제만 가능

<details>
  <summary>PaymentInfoBox.tsx</summary>

  ```typescript

const PaymentInfoBox = () => {
 
//회원 결제
function memberRequestPay() {
        const { IMP } = window;
        IMP.init('imp62564523');

        const data = {
            pg: paymentRadioSelectedValue === '신용카드' ? "html5_inicis" : "kakaopay.TC0ONETIME",
            pay_method: "card",
            merchant_uid: `${memberUid}`,
            customer_uid: mobile ? `${noneMemberCustomerUid}` : null,
            name: `${houseName} / ${Name}`,
            amount: TotalPrice - DiscountPrice,
            m_redirect_url: `https://shimpyo.o-r.kr/member-mobile-order-complete/${houseId}?roomId=${roomId}&couponId=${couponRadioId}&payMethod=${paymentRadioSelectedValue}&peopleCount=${GuestCount}&checkInDate=${moment(checkInDate).format('YYYY.MM.DD')}&checkOutDate=${moment(checkOutDate).format('YYYY.MM.DD')}`
        }

//결제 이후 백엔드로 데이터를 보내 결제 검증
        async function callback(response: RequestPayResponse) {
            const { success, error_code, error_msg, imp_uid, merchant_uid } = response;

            if (success) {
                await sendMemberPaymentRequest({
                    url: `${MEMBER_RESERVATION_API_PATH}`,
                    method: 'POST',
                    withCredentials: true,
                    body: {
                        impUid: imp_uid,
                        roomId: roomId,
                        couponId: couponRadioId,
                        merchantUid: merchant_uid,
                        payMethod: paymentRadioSelectedValue === '신용카드' ? 'KGINICIS' : 'KAKAO',
                        peopleCount: GuestCount,
                        checkInDate: moment(checkInDate).format('YYYY.MM.DD'),
                        checkOutDate: moment(checkOutDate).format('YYYY.MM.DD'),
                    },
                });
            } else {
                setOpen(false);
                setAlertOpen(true);
                setAlertMessage(error_msg);
            }
        }
        IMP.request_pay(data, callback);
    }

//비회원 결제
function noneMemberRequestPay() {
        const { IMP } = window;
        IMP.init('imp62564523');

        const data = {
            pg: paymentRadioSelectedValue === '신용카드' ? "html5_inicis" : "kakaopay.TC0ONETIME",
            pay_method: "card",
            merchant_uid: `${noneMemberMerchantUid}`,
            customer_uid: mobile ? `${noneMemberCustomerUid}` : null,
            name: `${houseName} / ${Name}`,
            amount: TotalPrice - DiscountPrice,
            buyer_name: `${nonMemberName}`,
            buyer_tel: `${nonMemberNumber}`,
            m_redirect_url: `https://shimpyo.o-r.kr/none-member-mobile-order-complete/${houseId}?roomId=${roomId}&payMethod=${paymentRadioSelectedValue}&name=${nonMemberName}&phoneNumber=${nonMemberNumber}&peopleCount=${GuestCount}&checkInDate=${moment(checkInDate).format('YYYY.MM.DD')}&checkOutDate=${moment(checkOutDate).format('YYYY.MM.DD')}`,
        }

//결제 이후 백엔드로 데이터를 보내 결제 검증
        async function callback(response: RequestPayResponse) {
            const { success, error_code, error_msg, imp_uid, merchant_uid } = response;

            if (success) {
                await sendNoneMemberPaymentRequest({
                    url: `${NON_MEMBER_RESERVATION_API_PATH}`,
                    method: 'POST',
                    body: {
                        impUid: imp_uid,
                        roomId: roomId,
                        merchantUid: merchant_uid,
                        payMethod: paymentRadioSelectedValue === '신용카드' ? 'KGINICIS' : 'KAKAO',
                        name: `${nonMemberName}`,
                        phoneNumber: `${nonMemberNumber}`,
                        peopleCount: GuestCount,
                        checkInDate: moment(checkInDate).format('YYYY.MM.DD'),
                        checkOutDate: moment(checkOutDate).format('YYYY.MM.DD'),
                    },
                });
            } else {
                setOpen(false);
                setAlertOpen(true);
                setAlertMessage(error_msg);
            }
        }
        IMP.request_pay(data, callback);
    }
}

  ```
</details>

