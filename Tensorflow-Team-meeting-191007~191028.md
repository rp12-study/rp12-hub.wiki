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

# RP12 Study TF 10/21 주간 회의

## 권성일
- **진행 상황**
  - relation module 과 baseline 학습 후 비교
  - duplicate remover 구현
- **향후 계획**
  - duplicate remover 구현 후 학습 비교
## 김경선
- **진행 상황**
  - default loader 구현
 - 코드리뷰
- **향후 계획**
  - feedback 반영
  - 네트워크 백본 구현

## 김승원
- **진행 상황**
  - 지난 주 발생한 C51 이슈(atari pong 환경에서 DQN 보다 느리게 learning 하는 것, 모든 hyperparameter 동일) 해결: C51 모듈별 다시 분석 결과 알고리즘 자체에 문제를 발견하지 못하였음. Hyperparameter 값은 동일하게 세팅하고, optimizer만 다르게 설정한 결과 논문과 유사한 그래프 얻음. 또한 Atari 다른 환경 - Breakout 에서 C51과 DQN의 learning curve를 비교해보니 논문과 일치함을 확인. Pong 환경이 상대적으로 agent가 학습하기 쉬운 게임이고, 모든 hyperparameter 및 optimizer 를 동일하게 설정하였기 때문에 발생한 이슈라고 생각됨
  - offline performance 측정을 위해 저자가 제공한 logged dataset를 google cloud에서 받음(pong 및 breakout환경)
  - 현재 online performance (DQN, C51, QR DQN)은 구현 완료
- **향후 계획**
  - 모든 알고리즘(DQN, C51, QR DQN, Ensemble DQN, REM DQN) 의 offline performance 측정예정(pong 및 breakout 2가지 환경에서 training 예정)
  - offline performance 구현 후 시간이 되면 online Ensemble DQN 및 REM DQN evaluation 예정

## 김태영 
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 장원준
- **진행 상황**
  - 논문에 나와있는 base model hyper parameter 로 학습 완료
  - colab guide 작성중
  - label smoothing 적용 -> BLEU score 상승.
  - newstest2015에 대해서는 score가 잘 나오지만, newstest2013, newstest2014에서는 bleu score가 1~2정도 낮게 나옴.
- **향후 계획**
  - refactoring
  - 2013, 2014 test data에 대한 bleu score를 높일 방법 찾기
  - 위 label smoothing을 tf 내장함수로 옮겨서 할 수 있는지 확인해봐야할듯.
  - ff layer hyper parameter 를 늘리면서 BLEU score 측정예정
  - 훈련소를 가야해서 다음 회의는 11월 22일부터 참여가능.

## 황준원
- **진행 상황**
  - 메인 학습 loop를 짜는 중에 전처리 코드와 학습 코드가 혼재되어 있어서 이를 분리하는 작업 진행
  - 대다수의 핵심 연산이 loss 계산에 있음을 확인하고 기본 틀에 loss를 먼저 빠르게 적용해보려고 함
- **향후 계획**
  - region, guidance 등을 제외하고 학습이 돌아가도록 loss을 구현할 예정

## 이승현
- **진행 상황**
  - 논문 작업으로 인해 진행 사항 없음
- **향후 계획**
  - Table 1, 2에 대한 실험 진행
  - TF 2.0 변환

## 전체 논의가 필요한 사항.
  - 　

# RP12 Study TF 10/28 주간 회의

## 권성일
- **진행 상황**
  - 논문 핵심인 relation module과 baseline 각각 학습 후 비교
  - duplicate remover에 대해서 논문 내용으로는 조금 부족해서, 좀 더 분석 중
- **향후 계획**
  - 성능이 더 나빠서, 코드 분석 필요
  - 퇴사이후로, 학습 pc가 없어서 코드 리팩토링 작업 예정

## 김경선
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 김승원
- **진행 상황**
  - online환경 및 pong env에서 REM DQN, Ensemble DQN performance 검증 완료(전체 알고리즘에 대하여 online setting performance는 모두 완료됨)
  - offline setting 및 pong env에서 알고리즘(QR DQN 및 REM DQN) 성능 evaluation 진행 중. 처음에는 offline 모드의 전체 데이터셋 (50 mil)을 이용하려 했으나 메모리 문제 및 트레이닝 시간이 오래 걸려  데이터셋 중 일부만 이용해서 offline agent evaluation 진행 중

- **향후 계획**
  - offline evaluation 계속 진행

## 김태영 
- **진행 상황**
  - 　
- **향후 계획**
  - 　

## 장원준
- **군대**

## 황준원
- **진행 상황**
  - Objective function 부분을 구현하고 있음
    - 일단 여러 term 중에서 REMD를 사용한 style loss와 Distance를 계산하는 content loss부터 구현해서 학습을 돌릴 수 있게 할 예정
    - 구현 후 학습 iteration과 함께 돌려보면서 로직 에러가 없는지 체크한 뒤 PR로 올릴 예정
- **향후 계획**
  - 학습 iteration을 포함한 기본 로직이 완성될 경우, region을 선택하고 이에 따라 loss를 주는 구조를 추가할 예정
  - 그 다음에 생략한 loss term들을 추가해서 전체 구조를 완성할 계획

## 이승현
- **진행 상황**
  - 논문 작업으로 인해 진행 사항 없음
- **향후 계획**
  - Table 1, 2에 대한 실험 진행
  - TF 2.0 변환

## 전체 논의가 필요한 사항.
  - 　

