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