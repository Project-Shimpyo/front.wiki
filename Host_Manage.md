# 📌 주요 기능

## ✔ 숙소 삭제
* 

### Code
<details>
  <summary>AccommodationFilter.tsx</summary>

  ```typescript

  ```
</details>

<br>

## ✔ 숙소 기본 정보
* 스크롤 메뉴 - useRef hook과 window.scrollTo를 활용해서 해당 메뉴로 이동 구현
*  
### Code
<details>
  <summary>HostingManageMain.tsx</summary>

  ```typescript
export default function HostingManageMain() {
  const { houseId } = useParams();
  const { sendRequest, responseData } = useAuthorizedRequest<any>({});
  const photoRef = useRef<HTMLDivElement>(null);
  const basicInfoRef = useRef<HTMLDivElement>(null);
  const amenityRef = useRef<HTMLDivElement>(null);
  const locationRef = useRef<HTMLDivElement>(null);
  const roomRef = useRef<HTMLDivElement>(null);
  const [scrollEventActive, setScrollEventActive] = useState<boolean>(true);

  const [originalAccommodationData, setOriginalAccommodationData] = useRecoilState(originalAccommodationDataState);
  const [originalRoomData, setOriginalRoomData] = useRecoilState(originalRoomDataState);
  const [originalPatchHouseReq, setOriginalPatchHouseReq] = useRecoilState(originalPatchHouseReqState);

  const [accommodationData, setAccommodationData] = useRecoilState(accommodationDataState);
  const [roomData, setRoomData] = useRecoilState(roomDataState);
  const [patchHouseReq, setPatchHouseReq] = useRecoilState(patchHouseReqState);

  const [selectedItemIndex, setSelectedItemIndex] = useState<number>(0);

  const scrollToElement = (ref: React.RefObject<HTMLDivElement>) => {
    if (ref.current) {
      setScrollEventActive(false);
      window.scrollTo({
        top: ref.current.offsetTop,
        behavior: 'smooth',
      });
      setTimeout(() => {
        setScrollEventActive(true);
      }, 1000);
    }
  };

  useEffect(() => {
    const handleScroll = () => {
      if (!scrollEventActive) return;
      const scrollPositionTop = document.documentElement.scrollTop || document.body.scrollTop;

      if (photoRef.current && scrollPositionTop >= photoRef.current.offsetTop) {
        setSelectedItemIndex(0);
      }
      if (basicInfoRef.current && scrollPositionTop >= basicInfoRef.current.offsetTop) {
        setSelectedItemIndex(1);
      }
      if (amenityRef.current && scrollPositionTop >= amenityRef.current.offsetTop) {
        setSelectedItemIndex(2);
      }
      if (locationRef.current && scrollPositionTop >= locationRef.current.offsetTop) {
        setSelectedItemIndex(3);
      }
      if (roomRef.current && scrollPositionTop >= roomRef.current.offsetTop) {
        setSelectedItemIndex(4);
      }
    };

    window.addEventListener('scroll', handleScroll);

    return () => {
      window.removeEventListener('scroll', handleScroll);
    };
  }, [scrollEventActive]);

  useEffect(() => {
    const fetchData = async () => {
      await sendRequest({ url: `/api/houses/${houseId}`, method: 'POST' });
    };
    fetchData();
  }, []);

  useEffect(() => {
    if (!responseData) return;
    if (responseData.isSuccess) {
      setAccommodationData(responseData.result.house);
      setRoomData(responseData.result.rooms);
      setOriginalAccommodationData(responseData.result.house);
      setOriginalRoomData(responseData.result.rooms);

      const { name, type, options, contents, postCode, sido, sigungu, fullAddress, lat, lng }: AccommodationData =
        responseData.result.house;
      const option = { wifi: false, pc: false, parking: false, bbq: false };
      if (options.length > 0) {
        options.forEach((v, i) => (option[v] = true));
      }

      const newPatchData = {
        name,
        type,
        option,
        contents,
        address: { postCode, sido, sigungu, fullAddress, lat, lng },
        patchImageReqs: [],
      };

      setPatchHouseReq(newPatchData);
      setOriginalPatchHouseReq(newPatchData);
    }
  }, [responseData]);

  return (
    <StyledFlexDiv>
      <StyledManageContainer>
        <StyledTitleContainer>
          <StyledName>{accommodationData?.name}</StyledName>
          <AccommodationDeleteButton houseId={houseId}></AccommodationDeleteButton>
        </StyledTitleContainer>
        <StyledContentsContainer>
          <StyledMenu>
            <StyledSubName>숙소 기본 정보</StyledSubName>
            <StyledNav>
              <StyledUl>
                {[
                  ['사진', photoRef],
                  ['숙소 기본 정보', basicInfoRef],
                  ['편의시설', amenityRef],
                  ['위치', locationRef],
                  ['객실', roomRef],
                ].map((item, index) => (
                  <StyledLi
                    key={index}
                    onClick={() => {
                      setSelectedItemIndex(index);
                      scrollToElement(item[1] as React.RefObject<HTMLDivElement>);
                    }}
                  >
                    <>{item[0]}</>
                  </StyledLi>
                ))}
              </StyledUl>
              <StyledMoveBar selectedIndex={selectedItemIndex} />
            </StyledNav>
          </StyledMenu>
          <StyledInfo>
            <AccommodationInfoItem
              houseId={houseId}
              editContents={<AccommodationEditPicture images={accommodationData?.houseImages as string[]} />}
              Ref={photoRef}
              label="사진"
            >
              <AccommodationPicture />
            </AccommodationInfoItem>
            <AccommodationInfoItem
              houseId={houseId}
              editContents={<AccommodationEditContents />}
              Ref={basicInfoRef}
              label="숙소기본정보"
            >
              <AccommodationContents />
            </AccommodationInfoItem>
            <AccommodationInfoItem
              houseId={houseId}
              editContents={<AccommodationEditAmenity />}
              Ref={amenityRef}
              label="편의시설"
            >
              <AccommodationAmenity />
            </AccommodationInfoItem>
            <AccommodationInfoItem
              houseId={houseId}
              editContents={<AddressInputContents />}
              Ref={locationRef}
              label="위치"
            >
              {accommodationData?.fullAddress}
            </AccommodationInfoItem>
            <RoomInfoItem houseId={houseId} editContents={<RoomEditInfo />} Ref={roomRef} label="객실">
              <RoomInfo />
            </RoomInfoItem>
          </StyledInfo>
        </StyledContentsContainer>
      </StyledManageContainer>
    </StyledFlexDiv>
  );
}

  ```
</details>