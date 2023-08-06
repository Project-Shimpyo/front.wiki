## 📌 주요 기능

### ✔ 등록된 숙소 조회
* 숙소 종류 필터링 (게스트 하우스, 호텔, 모텔, 펜션)

<details>
  <summary></summary>

  ```typescript

  ```
</details>

### ✔ 숙소 등록 버튼
* react-router-dom 라이브러리의 useNavigate hook을 통한 페이지 이동
* recoil의 useResetRecoilState으로 전역 상태 값을 default 값으로 초기화 (전역 상태로 관리하고 있던 숙소 관련 데이터 초기화)
* useMediaQuery 커스텀 훅을 사용하여 반응형 버튼 구현

<details>
  <summary>AccommodationRegistrationButton.tsx</summary>

  ```typescript
export default function AccommodationRegistrationButton({ children }: AccommodationRegistrationButtonProps) {
  const changePoint = useMediaQuery('(min-width: 780px)');
  const navigate = useNavigate();
  const resetStepState = useResetRecoilState(stepState);
  const resetAccommodationState = useResetRecoilState(accommodationState);
  const resetDisabledState = useResetRecoilState(disabledState);
  const resetAddressCheckState = useResetRecoilState(addressCheckState);
  const resetErrorModalState = useResetRecoilState(errorModalState);
  const resetImageDataState = useResetRecoilState(imageDataState);
  const resetImageListState = useResetRecoilState(imageListState);
  const resetRoomImageListState = useResetRecoilState(roomImageListState);

  const moveAccommodationPage = () => {
    resetStepState();
    resetAccommodationState();
    resetDisabledState();
    resetAddressCheckState();
    resetErrorModalState();
    resetImageDataState();
    resetImageListState();
    resetRoomImageListState();
    navigate(ACCOMMODATION_PAGE);
  };

  return (
    <StyledButton changePoint={changePoint} onClick={moveAccommodationPage}>
      <AiOutlinePlus size={20} />
      {changePoint && <div>{children}</div>}
    </StyledButton>
  );
}

  ```
</details>
<details>
  <summary>useMediaQuery.ts</summary>

  ```typescript

import { useEffect, useState } from 'react';

/**@param query  CSS 미디어쿼리 ex) "(min-width: 780px)" */

export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);

    const updateMatches = () => {
      setMatches(mediaQuery.matches);
    };

    updateMatches();
    mediaQuery.addEventListener('change', updateMatches);

    return () => {
      mediaQuery.removeEventListener('change', updateMatches);
    };
  }, [query]);

  return matches;
}

  ```
</details>