## Text Detection

1.  opencv 이용

    ```
    아래 두 방식 모두 특정 조건의 이미지에서만 잘 동작하는 한계를 보였다.
    ```

    - 적절한 threshold 선정

      <img src="README_Receipt_OCR.assets/threshold.PNG">

    - 가장 큰 rectangle 갖는 contour 탐색

      <img src="README_Receipt_OCR.assets/rectangle.PNG">

2.  Scene Text Detection 모델 이용

    - 모델 선정

      ```jsx
      Scene Text Detection 오픈소스로 현재 가장 우수하게 평가받고 있는 TextFuseNet과
      프로젝트에서 영수증 인식 API로 선정한 Clova 에서 오픈소스로 제공하는 Craft를 선정하여 비교를 진행했다.

      비교에는 TextFuseNet의 icdar2013, icdar2015, ctw1500, totaltext 모델 그리고
      Craft의 craft_mlt_25k.pth, craft_ic15_20k.pth 모델
      총 6개의 모델들을 준비한 영수증 이미지들을 이용해 테스트했다.

      테스트 결과 TextFuseNet의 ctw1500 모델이 검출하는 텍스트 영역의 범위가
      가장 적합하다고 판단하여 해당 모델을 선정하게 됐다.
      ```

    - TextFuseNet

      - icdar2013 / icdar2015

          <figure class="half">
            <img src="README_Receipt_OCR.assets/text_ic13.jpg" height="45%" width="45%">
            <img src="README_Receipt_OCR.assets/text_ic15.jpg" height="45%" width="45%">
          </figure>

      - ctw1500 / totaltext
          <figure class="half">
            <img src="README_Receipt_OCR.assets/text_ctw.jpg" height="45%" width="45%">
            <img src="README_Receipt_OCR.assets/text_tt.jpg" height="45%" width="45%">
          </figure>

    - Craft
      - craft_mlt_25k / craft_ic15_20k
          <figure class="half">
            <img src="README_Receipt_OCR.assets/craft_mlt_25k.jpg" height="45%" width="45%">
            <img src="README_Receipt_OCR.assets/craft_ic15_20k.jpg" height="45%" width="45%">
          </figure>
