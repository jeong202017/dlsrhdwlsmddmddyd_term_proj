# dlsrhdwlsmddmddyd_term_proj

인공지능응용및실습(4-2학기) 교과목의 최종 팀프로젝트를 다루는 레포지토리입니다.

## 프로젝트 개요

본 프로젝트는 GTA 데이터셋을 Cityscapes-dataset을 활용하여 city 스타일로 변환한 후, **DeepLabV3+ (Backbone: MobileNet)** 모델을 이용해 mIoU(Mean Intersection over Union)를 연산하고, 원본 이미지와 생성된 이미지 각각에 대해 **FID (Fréchet Inception Distance)** 를 측정하는 인공지능 응용 프로젝트입니다.  
자세한 프로젝트 설명은 첨부된 PDF 및 PPT 파일을 참고해주시기 바랍니다.

## 주요 진행 내용

- **City 스타일 변환:** GTA 데이터를 Cityscapes 데이터셋의 스타일로 변환  
- **세분화 & 평가 모델:**  
  - **DeepLabV3+ with MobileNet**을 활용하여 변환된 이미지의 mIoU(Mean Intersection over Union) 연산  
  - 변환 전/후 이미지에 대해 각각 **FID**(Fréchet Inception Distance) 값 산출

## 본인의 기여 내용

- **AdaIN**(Adaptive Instance Normalization)을 활용하여 이미지 변환을 수행
- 변환된 이미지는 다음 두 가지 방식으로 생성됨:
  - Cityscapes-dataset 전체 이미지 평균에 해당하는 **Global 이미지**와 1:1 매칭
  - 데이터셋에서 랜덤하게 선택된 **Random 이미지**와 1:1 매칭하여 생성
- 생성된 이미지는 아래 링크에서 다운로드받아 확인 가능  
  [프로젝트 결과 이미지(Google Drive)](https://drive.google.com/file/d/1lOKMsyI4AKQK3tQ7r7RNWy2nivkevB5c/view)

## 참고

- 첨부파일에 프로젝트에 대한 자세한 내용이 포함되어 있습니다 (PDF, PPT)
