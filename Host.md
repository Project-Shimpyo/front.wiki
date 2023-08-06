## 📌 주요 기능

### ✔ 등록된 숙소 조회
* 숙소 종류 필터링 (게스트 하우스, 호텔, 모텔, 펜션)
* 개별 숙소 클릭 시 
   *  숙소 삭제 - REST API - delete요청
   *  숙소 디테일 페이지 이동, 숙소 수정 페이지 이동 - react-router-dom 라이브러리의 useNavigate hook을 통한 페이지 이동

#### CODE
<details>
  <summary>AccommodationFilter.tsx</summary>

  ```typescript
export default function AccommodationFilter({ setAccommodationList, setRoomList }: AccommodationFilterProps) {
  const originAccommodationList = useRecoilValue(originalAccommodationListState);
  const [selectedAccommodationId, setSelectedAccommodationId] = useRecoilState(selectedAccommodationIdState);
  const [roomReservationStatus, setRoomReservationStatus] = useRecoilState(roomReservationStatusState);
  const [roomListTotalPage, setRoomListTotalPage] = useRecoilState(roomListTotalPageState);
  const [roomListTotalElement, setRoomListTotalElement] = useRecoilState(roomListTotalElementState);
  const [originalRoomList, setOriginalRoomList] = useRecoilState(originalRoomListState);

  const [activeButton, setActiveButton] = useState('ALL');

  const handleButtonClick = (accommodationType: string) => {
// 숙소별 예약 내역 조회를 위한 초기화 과정
    setSelectedAccommodationId(0);
    setRoomList([]);
    setOriginalRoomList([]);
    setRoomReservationStatus('USING');
    setRoomListTotalPage(0);
    setRoomListTotalElement(0);

// 본 기능
    if (activeButton === accommodationType) {
      setActiveButton('ALL');
      setAccommodationList(originAccommodationList);
    } else {
      setActiveButton(accommodationType);

      if (originAccommodationList.length > 0) {
        const newAccommodationList = [...originAccommodationList];
        const filteredNewAccommodationList = newAccommodationList.filter(
          accommodation => accommodation.houseType === accommodationType,
        );
        setAccommodationList(filteredNewAccommodationList);
      }
    }
  };

  return (
    <StyledFilterContainer>
      <StyledFilterButton active={activeButton === 'GUEST'} onClick={() => handleButtonClick('GUEST')}>
        {AccommodationIconMap.GUEST}
        <p>게스트하우스</p>
      </StyledFilterButton>
      <StyledFilterButton active={activeButton === 'HOTEL'} onClick={() => handleButtonClick('HOTEL')}>
        {AccommodationIconMap.HOTEL}
        <p>호텔</p>
      </StyledFilterButton>
      <StyledFilterButton active={activeButton === 'MOTEL'} onClick={() => handleButtonClick('MOTEL')}>
        {AccommodationIconMap.MOTEL}
        <p>모텔</p>
      </StyledFilterButton>
      <StyledFilterButton active={activeButton === 'PENSION'} onClick={() => handleButtonClick('PENSION')}>
        {AccommodationIconMap.PENSION}
        <p>펜션</p>
      </StyledFilterButton>
    </StyledFilterContainer>
  );
}

  ```
</details>
<details>
  <summary>AccommodationItem.tsx</summary>

  ```typescript
// 숙소 삭제 시
const deleteAccommodation = async () => {
    if (originalRoomList.length > 0) {
      alert('예약내역이 존재하기때문에 삭제하실 수 없습니다.');
      setOpenModal(false);
      return;
    }

    try {
      await sendRequest({ url: `/user/houses/${data.id}`, method: 'DELETE' });
    } catch (err) {
      console.log(err);
    }
  };

  useEffect(() => {
    if (!responseData) return;
    const fetchData = async () => {
      try {
        await accommodationSendRequest({ url: ACCOMMODATION_API });
      } catch (err) {
        console.log(err);
      }
    };

    if (responseData.isSuccess) {
      alert('숙소 삭제가 완료되었습니다.');
      fetchData();
      setOpenModal(false);
    } else {
      alert('숙소 삭제가 완료되지않았습니다.');
      setOpenModal(false);
    }
  }, [responseData]);
  ```
</details>
<details>
  <summary>AccommodationOption.tsx</summary>

  ```typescript

interface AccommodationOptionProps {
  houseId: number;
  onClick: () => void;
}

export default function AccommodationOption({ houseId, onClick }: AccommodationOptionProps) {
  const navigate = useNavigate();

  const moveDetailPage = (e: React.MouseEvent) => {
    e.stopPropagation();
    navigate(`/detail/${houseId}`);
  };

  const moveManagePage = (e: React.MouseEvent) => {
    e.stopPropagation();
    navigate(`/hosting/${houseId}`);
  };

  return (
    <StyledOptionContainer>
      <StyledOption onClick={moveDetailPage}>숙소 새창열기</StyledOption>
      <StyledOption onClick={moveManagePage}>숙소수정</StyledOption>
      <StyledOption onClick={onClick}>숙소삭제</StyledOption>
    </StyledOptionContainer>
  );
}
  ```
</details>

<br>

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
