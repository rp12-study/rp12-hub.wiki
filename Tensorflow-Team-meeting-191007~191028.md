# Members - Paper
- [이승현 - Variational Information Distillation for Knowledge Transfer](http://openaccess.thecvf.com/content_CVPR_2019/papers/Ahn_Variational_Information_Distillation_for_Knowledge_Transfer_CVPR_2019_paper.pdf)
- [권성일 - Relation Networks for Object Detection](http://openaccess.thecvf.com/content_cvpr_2018/papers/Hu_Relation_Networks_for_CVPR_2018_paper.pdf)
- [김경선 - Revisiting Local Descriptor based Image-to-Class Measure for Few-shot Learning](http://openaccess.thecvf.com/content_CVPR_2019/papers/Li_Revisiting_Local_Descriptor_Based_Image-To-Class_Measure_for_Few-Shot_Learning_CVPR_2019_paper.pdf)
- [김승원 - Striving for Simplicity in Off-policy Deep Reinforcement Learning](https://arxiv.org/abs/1907.04543)
- [김태영 - Stand-Alone Self-Attention in Vision Models](https://arxiv.org/abs/1906.05909)
- [장원준 - Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)
- [황준원 - Style Transfer by Relaxed Optimal Transport and Self-Similarity](https://github.com/nuxlear/STROTSS-keras)

# RP12 Study TF 10/07 주간 회의

## 권성일
- **진행 상황**
  - RPN 학습 중 
  - RoI Network 코드 검증
- **향후 계획**
  - 기존 논문이 batch size 1이라서 너무 느려서 batch 단위로 학습 할 수 있게 code 수정
  - P100 에서 RPN + RoI end2end로 학습
  - Relation Module 검증
## 김경선
- **진행 상황**
  - Paper review 작성
- **향후 계획**
  - meta learning, metric learning 대표 알고리즘 리뷰 (토요일부터 진행 가능할것으로 예상)

## 김승원
- **진행 상황**
  - Paper review 작성
  - 이때까지 구현한 알고리즘(Nature DQN, C51, QR DQN, Ensemble 및 REM DQN)을 코드 가독성 좋게 모듈별 분리, 정리(online setting, atari pong 환경)
- **향후 계획**
  - offline setting 에서 위의 5개 알고리즘 evaluation 진행예정(아타리 게임 중 2~3 개 환경 선별하여 실험 예정)

## 김태영
- **진행 상황**
  - AACN와 SASA Pytorch 소스코드 비교 시작
    - https://github.com/leaderj1001/Attention-Augmented-Conv2d
    - https://github.com/leaderj1001/Stand-Alone-Self-Attention
- **향후 계획**
  - AACN 논문 리뷰 및 PDF 생성
  - AACN와 SASA Pytorch 소스코드 비교 완료
- **약어**
  - AACN : Attention Augmented Convolutional Networks
  - SASA : Stand Alone Self Attention in Vision Models 

## 장원준
- **진행 상황**
  - base model hyper parameter tuning중. 기본적인 모델 구현 및 학습, BLEU score 측정 등은 완료.
  - label smoothing을 적용을 안했다를 발견함. Hyper parameter tuning 하면서 label smoothing 코드를 추가해서 얼마나 성능이 올라가는지 확인해야함.
- **향후 계획**
  - hyperparameter tuning.
  - label smoothing 적용.

## 황준원
- **진행 상황**
  - 간단한 논문 리뷰를 작성
  - 기존 코드를 진행 중에 style transfer가 단순히 Model 꼴로 만들어 학습하기 어려움을 확인.
    - 기존 코드를 Keras Model을 subclassing하여 sub-models들로 만들어 사용하기로 결정
    - feature extraction을 위한 VGG16_pt, Laplacian pyramid 관련 모델을 keras Model로 구현
- **향후 계획**
  - 분야의 특성 상 입력에 gradient를 update해야 하기 때문에 단순 keras Model로 하기 어려울 것 같음
    - tf 2.0의 GradientTape? Low level의 keras.backend?
    - 이 부분을 해결하면 핵심 부분이 많이 완료되고 이후에는 부가적인 걸 추가하는 형태일 듯

## 이승현
- **진행 상황**
  - 계속해서 parameter tuning 중… tuning 가능한 것들이 거의 남아있지 않은 상황
  - 현재 TF2.0으로 몇 가지 실험 진행 중. 어느 정도 framework이 완성되면 VID도 구현 예정
- **향후 계획**
  - 몇 번 더 시도해본 후 성과가 없으면 가장 높은 성능을 보인 조합으로 결정

## 전체 논의가 필요한 사항.
- 코드 리뷰 조
  - 1조-이승현, 김승원, 김태영, 장원준
    - 이승현 → 김승원
    - 김승원 → 이승현
    - 김태영 → 장원준
    - 장원준 → 김태영
  - 2조-권성일, 김경선, 황준원
    - 권성일 → 황준원
    - 황준원 → 김경선
    - 김경선 → 권성일
- 다음 미팅 까지 코드 리뷰 후 이슈 올리기

# RP12 Study TF 10/14 주간 회의

## 권성일
- **진행 상황**
  - Relation Module 구현 완료
  - Duplicate Remover 구현 중
- **향후 계획**
  - Duplicate Remover 구현 완료
  - Faster R-CNN 각 모듈 붙인 후 학습 및 Test
  - 코드 리뷰
## 김경선
- **진행 상황**
  - StanfordDog
  - StanforCar
  - CubBird
  - 데이터셋 부문 
- **향후 계획**
  -  코드 리뷰 완료
  - 5way1shot 완료
  - Cubird 확인 부문(w/ feedback): 현저자의 진행방식은 특별한 전처리 없이 rgb모드로 처리하고 있는상황. 그러나 각각 사용자 마다 특유의 처리 사항이있기 때문에 해당사항에 대해 전처리부문 비교 (resize etc).

## 김승원
- **진행 상황**
  - 기존에 구현한 C51 DQN에서 categorical algorithm을 for loop 없애고 vectorized 버전으로 다시 구현해서 속도 높임
  - online 환경, atari pong env에서 C51 DQN 의 learning curve (reward per episode)가 classic DQN 보다 완만한 것이 확인되어(논문 결과와 상반) 코드 다시 수정 및 추가 실험 중
  - Readme 업데이트
  - 코드 리뷰 진행
- **향후 계획**
  - C51 online performance를 논문과 일치시키기
  - offline 환경에서 evaluation 진행하기

## 김태영 
- **진행 상황**
  - AACN와 SASA Pytorch 소스코드 비교 시작
    - https://github.com/leaderj1001/Attention-Augmented-Conv2d
    - https://github.com/leaderj1001/Stand-Alone-Self-Attention
- **향후 계획**
  - AACN 논문 리뷰 및 PDF 생성
  - AACN와 SASA Pytorch 소스코드 비교 완료
- **약어**
  - AACN : Attention Augmented Convolutional Networks
  - SASA : Stand Alone Self Attention in Vision Models 

## 장원준
- **진행 상황**
  - label smoothing을 추가하여 학습중. 수요일이면 학습이 끝날듯.
  - hyper parameter를 건드려보는중. 훈련소 전 까지 계속 바꾸면서 학습 돌려볼듯. 기기의 한계로 2-3번정도 해볼 수 있을듯함.
  - 논문 - 코드 형태로 가이드 colab notebook 제작중.
  - tf 2.0 autograph에 dataset을 붙이면 iteration 하지 못하고있어 여러가지 시도중. 일단 python iteration 하고 단일 training step에 auto graph를 붙여서 학습중.
- **향후 계획**
  - 코드리뷰
  -  refactoring. 가독성 높이기.
  - 일부 custom 함수들 tf 내장 함수로 대체할 수 있는지 refactoring을 해볼 예정
  - 논문 - 코드 형태로 가이드 colab notebook 제작 마무리.

## 황준원
- **진행 상황**
  - SOSCON 발표 준비 때문에 시간이 부족해 진행하지 못함
- **향후 계획**
  -  부가적인 코드보다 핵심 style transfer 내용만 빠르게 구현해 돌려볼 예정. 
  -  현재 style transfer의 메인 iteration을 돌리는 모델을 짜야 함

## 이승현
- **진행 상황**
  - 코드 리뷰 완료
  - 현재 hyper-parameter로 결정, 논문의 수치보다 낮은 상황임. 여러 번의 시도를 했으나 동일한 성능을 구현하는 것은 어렵다고 판단되었고, 원저자의 코드도 레포가 삭제되어 참고할 수 없는 상황.
- **향후 계획**
  -  확정된 코드를 이용하여 table 1, 2에 대한 성능 확인.

## 전체 논의가 필요한 사항.
  - 다음 주 미팅 전까지 코드 리뷰 마무리 하기!!!
  - remind : pull request가 올라올 때마다 코드 리뷰 담당자가 확인 및 논의 후 merge

