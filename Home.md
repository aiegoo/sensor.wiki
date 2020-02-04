Welcome to the sensor wiki!
## Rich Data, Poor Data:
---
Getting the most out of sensors 
[link](https://reality.ai/machine-learning-for-sensors-and-signal-data/)

1. Accelerometers 및 진동 센서
```
 진동 측정 - RMS, peaktopeak 방식으로 움직임 파장의 크기를 보고 에너지의 크기를 계산함 /
  a. 안전의 훼손 되었는지 (out of balance)
  b. 충격 여부를 판가름 할 수 있음.
```

2. 유지보수 관리 관점
```
단순한 진동 측정이 산업 응용분야에 활용된다면 진동의 특성의 변화를 구분하여 노후와 및 보수의 필요성을 분석 및 예측 할 수 있다.
이렇게 하기 위해서는 RMS 에너지의 촘촘한 측정 데이타를 구하고 활용 할 수 있어야 한다.
  a. trained vibration analytics (ml 진동 분석)은 FFT라는 Fast Fourier Transform을 이용하여 특이 피크갑으로 주파수대(frequency band) 에너지 변화를 측정한다.

```
:one:
Reality AI
1. 센서 데이타의 그래프
![multidimensional time waveforms](https://user-images.githubusercontent.com/42961200/73708901-f9a56080-4742-11ea-832d-90418c252e19.png)

2. FFT 데이타 변경 X: frequency band  Y: intensity
![image](https://user-images.githubusercontent.com/42961200/73709099-80f2d400-4743-11ea-8b58-634c97b9e009.png)

3. Time-waveform data - 상태 변화, 보수 이슈 및 비정상적 작동을 한번에 시각화로 보여 줌.
![image](https://user-images.githubusercontent.com/42961200/73709264-ee9f0000-4743-11ea-8f3f-c258e4b86a8d.png)


:grey_exclamation:
- high-sampling rate (연속적 신호로 얻은 이산적인 신호 샘플링 횟수) \
  소리 - 8 - 44kHz <br>
  가속기 - 25Hz  and up \
  기타 모든 파형 주파를 가진 데이타 

- 압력 및 온도 센서 데이타의 경우 로그기록과 시간특성이 길기 때문에 일반적인 머신러닝 방식은 적용 되지 않는다.

![image](https://user-images.githubusercontent.com/42961200/73713855-375db580-4752-11ea-946c-9c2d8dbbe920.png)

![image](https://user-images.githubusercontent.com/42961200/73713889-5a886500-4752-11ea-9d9d-daba0615ab74.png)

![image](https://user-images.githubusercontent.com/42961200/73713909-712ebc00-4752-11ea-9c7a-8c3659e4e30b.png)

![image](https://user-images.githubusercontent.com/42961200/73714089-1d70a280-4753-11ea-888d-0889a7aad60f.png)

---

General methodology [link](https://iopscience.iop.org/article/10.1149/1945-7111/ab67a8)

![image](https://user-images.githubusercontent.com/42961200/73714164-64f72e80-4753-11ea-82d5-57f59efc20bf.png)


![image](https://user-images.githubusercontent.com/42961200/73714255-aee01480-4753-11ea-95f6-ae2fdf3c4230.png)

![image](https://user-images.githubusercontent.com/42961200/73714361-fcf51800-4753-11ea-899b-f7eda5ae2e8a.png)

![image](https://user-images.githubusercontent.com/42961200/73714449-404f8680-4754-11ea-8b33-78759e8d8d00.png)

![image](https://user-images.githubusercontent.com/42961200/73714507-5eb58200-4754-11ea-8b71-b9fb0e0b7e17.png)

![image](https://user-images.githubusercontent.com/42961200/73714582-99b7b580-4754-11ea-82a4-5a23a986f8c8.png)

