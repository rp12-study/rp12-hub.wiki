# Members - Paper
- [이승현 - Variational Information Distillation for Knowledge Transfer](http://openaccess.thecvf.com/content_CVPR_2019/papers/Ahn_Variational_Information_Distillation_for_Knowledge_Transfer_CVPR_2019_paper.pdf)
- [권성일 - Relation Networks for Object Detection](http://openaccess.thecvf.com/content_cvpr_2018/papers/Hu_Relation_Networks_for_CVPR_2018_paper.pdf)
- [김경선 - Revisiting Local Descriptor based Image-to-Class Measure for Few-shot Learning](http://openaccess.thecvf.com/content_CVPR_2019/papers/Li_Revisiting_Local_Descriptor_Based_Image-To-Class_Measure_for_Few-Shot_Learning_CVPR_2019_paper.pdf)
- [김승원 - Striving for Simplicity in Off-policy Deep Reinforcement Learning](https://arxiv.org/abs/1907.04543)
- [김태영 - Stand-Alone Self-Attention in Vision Models](https://arxiv.org/abs/1906.05909)
- [장원준 - Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)
- [황준원 - Style Transfer by Relaxed Optimal Transport and Self-Similarity](https://github.com/nuxlear/STROTSS-keras)

# RP12 Study TF 1202 주간 회의

## 권성일
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 김경선
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 김승원
- **진행 상황**
  - 없음
- **향후 계획**
  -코드 정리

## 김태영 
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 장원준
- **진행 상황**
  - BLEU calculate 코드 master branch에 추가
  - colab guide notebook 정리
- **향후 계획**
  - validation 비율을 줄여 전체 데이터셋 학습
  - colab guide notebook 영어 버전 제작


## 황준원
- **진행 상황**
  - 학습 속도를 해결함
  - 업데이트하는 변수가 이미지가 아니라 라플라시안 피라미드임을 확인하고 변경
  - region sampling을 랜덤 기반으로 작성
  - 위 방식으로 구현한 로직으로 학습을 진행, 결과는 바뀌긴 하지만 잘 되는 것은 아님
- **향후 계획**
  - 논문에서 사용한 예제를 사용해 학습해보고, 학습 로직을 다듬을 예정
  - 이후 loss term 추가할 계획

## 이승현
- **진행 상황**
  - TF2.0 변환 중. 추가적인 일이라 다른 모델에 대한 실험을 하려고 했는 데 성능이 향상되지 않음. 모델 문제인지 feature map을 sensing하는 방법의 문제인지 확인 필요.
- **향후 계획**
  - 문제 확인 및 재실험

## 전체 논의가 필요한 사항.
  - 2차 공유의 각 PR에 대해서 코드 리뷰를 진행해야 함. 
  - 각 조 별로 코드 리뷰를 진행

# RP12 Study TF 1209 주간 회의

## 권성일
- **진행 상황**
  - base line과 비교했을때, relation module 이 들어 갔을 경우 성능이 떨어짐
- **향후 계획**
  - 여태까지 작성한  src 정리 및 성능 비교 테스트 upload

## 김경선
- **진행 상황**
  - default dataset 외 두 가지 dataset부분 추가완료 
- **향후 계획**
  - 5way nshot 부문 

## 김승원
- **진행 상황**
  - 없음
- **향후 계획**
  -코드 정리

## 김태영 
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 장원준
- **진행 상황**
  - 회사 연말 일정으로 진행 못함
- **향후 계획**
  - guide notebook 계속 못한것 끝내기
  - tf 2.1로 tensorflow version up


## 황준원
- **진행 상황**
  - 이번 주에 일정이 많아 진행하지 못함
- **향후 계획**
  - 지난번과 같이 논문에 쓰인 데이터로 학습 과정을 검증한 뒤에, loss term부터 추가할 예정

## 이승현
- **진행 상황**
  - TF2.0 코드 확인 결과 구현 문제로 보이지 않음. Variational information을 구하기 위한 feature map의 위치에 dependency가 크다는 기법이 자체적으로 가지고 있는 문제로 보임. 
  - 추가적인 검증은 필요하지 않을 것으로 보임
- **향후 계획**
  - 공유를 위한 코드 재확인 및 가능하다면 추가실험도 진행

## 전체 논의가 필요한 사항.
  - 12/23까지 추가적인 진행사항 반영하고 코드 리뷰 진행 하기.
  - 1/6까지 코드리뷰 issue로 올리기

