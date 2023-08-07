# 📌 주요 기능

## ✔ 숙소 등록 단계별 과정 구현
* recoil로 단계별 페이지 숫자 전역 상태 관리 - page 컴포넌트에서 switch문으로 각 page contents 컴포넌트 return (렌더링) 
* 
   *  
   * 

### Code

<details>
  <summary>Accommodation.tsx</summary>

  ```typescript
export default function Accommodation() {
  const stepNumber = useRecoilValue(stepState);

  return (
    <StyledContainer>
      <AccommodationHeader />
      <StyledMain>
        {(() => {
          switch (stepNumber) {
            case 0:
              return <StartContents></StartContents>;
            case 1:
              return <StepStartContents step="ONE"></StepStartContents>;
            case 2:
              return <AccommodationTypeContents></AccommodationTypeContents>;
            case 3:
              return <AccommodationAddressContents></AccommodationAddressContents>;
            case 4:
              return <AccommodationAddressCheckContents></AccommodationAddressCheckContents>;
            case 5:
              return <StepStartContents step="TWO"></StepStartContents>;
            case 6:
              return <AccommodationAmenityInfoContents></AccommodationAmenityInfoContents>;
            case 7:
              return <AccommodationAddPictureContents></AccommodationAddPictureContents>;
            case 8:
              return <AccommodationNameContents></AccommodationNameContents>;
            case 9:
              return <AccommodationDetailContents></AccommodationDetailContents>;
            case 10:
              return <StepStartContents step="THR"></StepStartContents>;
            case 11:
              return <AccommodationRoomContents></AccommodationRoomContents>;
            case 12:
              return <StepStartContents step="FOR"></StepStartContents>;
            case 13:
              return <DetailStaticContents></DetailStaticContents>;
            case 14:
              return <AccommodationCompleteContents></AccommodationCompleteContents>;
            default:
              return null;
          }
        })()}
      </StyledMain>
      <AccommodationFooter />
    </StyledContainer>
  );
}
  ```
</details>

<br>

## ✔ 
* 
* 

### Code

<details>
  <summary></summary>

  ```typescript

  ```
</details>