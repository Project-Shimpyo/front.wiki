# 📌 주요 기능

## ✔ 숙소 등록 단계별 과정 구현
* recoil로 단계별 페이지 숫자 전역 상태 관리 - page 컴포넌트에서 switch문으로 각 page contents 컴포넌트 렌더링
* 숙소 등록 과정 시각화를 위한 gauge bar - 전역상태값과 css transition, transform을 활용
* 숙소 타입 radio button 형식으로 구현
* 주소 자동 완성 - 구글 Maps API에서 제공하는 객체 및 메서드 활용(places객체, AutocompleteService 메서드), 전역 타입 선언
* geolocation API을 활용하여 현재 위치 정보 얻기
* Kakao Map Web API를 활용하여 위도 및 경도에 따른 위치 지도 구현
* 숙소 편의시설 check box 형식으로 구현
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
<details>
  <summary>StepBar.tsx</summary>

  ```typescript
interface StepProps {
  stepOne?: number;
  stepTwo?: number;
  stepThree?: number;
  progress: number;
}

export default function StepBar() {
  const gauge = useRecoilValue(stepGaugeSelector) as number[];

  const [stepOne, setStepOne] = useState<number>(0);
  const [stepTwo, setStepTwo] = useState<number>(0);
  const [stepThree, setStepThree] = useState<number>(0);
  const [stepFour, setStepFour] = useState<number>(0);

  const progress = Math.floor((gauge[1] / gauge[2]) * 100);

  useEffect(() => {
    if (gauge[0] === 1) {
      setStepOne(progress);
      setStepTwo(0);
      setStepThree(0);
      setStepFour(0);
    } else if (gauge[0] === 2) {
      setStepOne(100);
      setStepTwo(progress);
      setStepThree(0);
      setStepFour(0);
    } else if (gauge[0] === 3) {
      setStepOne(100);
      setStepTwo(100);
      setStepThree(progress);
      setStepFour(0);
    } else if (gauge[0] === 4) {
      setStepOne(100);
      setStepTwo(100);
      setStepThree(100);
      setStepFour(progress);
    }
  }, [progress, gauge]);

  return (
    <Container>
      <Step>
        <Progress stepOne={stepOne} progress={progress}></Progress>
      </Step>
      <Step>
        <Progress stepTwo={stepTwo} progress={progress}></Progress>
      </Step>
      <Step>
        <Progress stepThree={stepThree} progress={progress}></Progress>
      </Step>
      <Step>
        <Progress stepThree={stepFour} progress={progress}></Progress>
      </Step>
    </Container>
  );
}
  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>
<details>
  <summary></summary>

  ```typescript

  ```
</details>