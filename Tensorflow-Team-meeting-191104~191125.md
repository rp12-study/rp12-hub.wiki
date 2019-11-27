# Members - Paper
- [이승현 - Variational Information Distillation for Knowledge Transfer](http://openaccess.thecvf.com/content_CVPR_2019/papers/Ahn_Variational_Information_Distillation_for_Knowledge_Transfer_CVPR_2019_paper.pdf)
- [권성일 - Relation Networks for Object Detection](http://openaccess.thecvf.com/content_cvpr_2018/papers/Hu_Relation_Networks_for_CVPR_2018_paper.pdf)
- [김경선 - Revisiting Local Descriptor based Image-to-Class Measure for Few-shot Learning](http://openaccess.thecvf.com/content_CVPR_2019/papers/Li_Revisiting_Local_Descriptor_Based_Image-To-Class_Measure_for_Few-Shot_Learning_CVPR_2019_paper.pdf)
- [김승원 - Striving for Simplicity in Off-policy Deep Reinforcement Learning](https://arxiv.org/abs/1907.04543)
- [김태영 - Stand-Alone Self-Attention in Vision Models](https://arxiv.org/abs/1906.05909)
- [장원준 - Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)
- [황준원 - Style Transfer by Relaxed Optimal Transport and Self-Similarity](https://github.com/nuxlear/STROTSS-keras)

# RP12 Study TF 10/28 주간 회의

## 권성일
- **진행 상황**
  - relation module source code 리팩토링
  - 논문과 달리 module을 넣었을 때 성능 저하 이슈
- **향후 계획**
  - 성능 저하 이슈 분석
  - duplicate remover src 구현
  - gpu 리소스가 없어서 소스 분석과 수정 예정
## 김경선
- **진행 상황**
  - 이번주 면접일정으로 진행사항없음
- **향후 계획**
  - 전주계획 진행

## 김승원
- **진행 상황**
  - offline performance evaluation 진행 중인데 dataset 이 총 50mil 이라 구글 클라우드 가상환경으로 실험중
  - 메모리 한계때문에 데이터셋 10%만 사용해서 performance evaluation 진행. 성능이 논문(10% 데이터만 사용한 성능)보다 현저하게 낮게 나옴
- **향후 계획**
  - 데이터셋 사용비율을 증가시켜 추가 실험예정

## 김태영 
- **진행 상황**
  - AACN 파이토치 소스코드 분석 (https://github.com/leaderj1001/Attention-Augmented-Conv2d/blob/master/attention_augmented_conv.py)
- **향후 계획**
  - AACN 논문 리뷰 작성
  - SASA 파이토치 소스코드 분석
  - SASA 논문 리뷰 작성

## 장원준
- **군대**

## 황준원
- **진행 상황**
  - 기초적인 objective function 구현 완료
  - 학습 iteration과 입력 이미지의 update 구현 중
    - 여기서 에러가 많이 나서 삽질 중
- **향후 계획**
  - 학습 iteration과 update 구현 완성 후 테스트

## 이승현
- **진행 상황**
  - 논문 작업으로 인해 진행 사항 없음
- **향후 계획**
  - Table 1, 2에 대한 실험 진행
  - TF 2.0 변환

## 전체 논의가 필요한 사항.
  - 전체 회의를 한번 더 해야할 것으로 보임
    - 스터디 일정 조정 필요
    - 밋업 일정 확정 필요

# RP12 Study TF 11/11 주간 회의

## 권성일
- **진행 상황**
  - duplicate remover 구현 및 단위 Test 완료
  - relation unit 버그 발견 및 코드 수정 
- **향후 계획**
  - relation module 추가해서 재 학습
  - duplicate remover loss 구현 예정

## 김경선
- **진행 상황**
  - 　

## 김승원
- **진행 상황**
  - 데이터셋 30%, 50%만 사용해서 qr dqn 및 rem dqn performance evaluation 진행. 성능이 논문보다 현저하게 낮게 나옴
- **향후 계획**
  - 코드 정리

## 김태영 
- **진행 상황**
  - SASA 파이토치 소스 코드 분석
- **향후 계획**
  - AACN 논문 리뷰 작성 (분석된 AACN 파이토치 소스코드와 함께)
  - SASA 논문 리뷰 작성 (분석된 SASA 파이토치 소스코드와 함께)

## 장원준
- **군대**

## 황준원
- **진행 상황**
  - 커스텀 train_on_batch() 함수 작성 완료 및 런타임 테스트 패스
  - 실제 gradient가 반영되면서 학습이 되는지 검증이 필요
- **향후 계획**
  - 먼저 학습을 진행해서 결과가 나오는지 확인하는 게 최우선
  - loss term 들과 region sampling 등을 이어서 구현할 예정

## 이승현
- **진행 상황**
  - 논문 작업으로 인해 진행 사항 없음
- **향후 계획**
  - Table 1, 2에 대한 실험 진행
  - TF 2.0 변환

## 전체 논의가 필요한 사항.
  - 이번 주말까지 PR 올리기

# RP12 Study TF 11/18 주간 회의

## 권성일
- **진행 상황**
  - Duplicate Remover Loss Layer 구현 중
- **향후 계획**
  - Relation Module 학습 후 Base Line과 비교
  - Loss Layer Module Test

## 김경선
- **진행 상황**
 - torch nn <-> tf.nn
  - 금주 면접으로 큰 진행사항 없음
- **향후 계획**
  - 21일 이후 남은 실험 진행

## 김승원
- **진행 상황**
  - 진행사항 없음
- **향후 계획**
  - 코드 정리 및 업로드

## 김태영 
- **진행 상황**
  - SASA 파이토치 소스를 TF로 포팅 시작
- **향후 계획**
  - SASA 파이토치 소스 제작자 자문 예정

## 장원준
- ** 군대**

## 황준원
- **진행 상황**
  - train_on_batch / test_on_batch 등 학습 iteration 구현 완료
  - 하지만 학습이 오래 걸리고, 결과가 두드러지게 나오지 않는 문제가 있음
- **향후 계획**
  - region sampling을 구현해 학습 속도를 높이고 난 후, 학습 로직의 디버깅 예정

## 이승현
- **진행 상황**
  - 남은 실험 진행 중 학습 코드에 약간 비효율적인 부분이 있지만 수정 없이 진행할 예정
  - 이번 주 중에 실험이 끝날 것으로 예상됨
- **향후 계획**
  - 실험 완료 후 TF2.0 tutorial을 보면서 기존 코드를 더 효율적인 방향으로 reformatting.

## 전체 논의가 필요한 사항.
 - 　

# RP12 Study TF 11/25 주간 회의

## 권성일
- **진행 상황**
  - 하이퍼 파라미터 조절 해서 학습
  - relation module을 추가 했을때 baseline 보다 성능 저하 이슈
- **향후 계획**
  - duplicate remover loss 구현
  - 성능 저하 이슈 분석
 
## 김경선
- **진행 상황**
  - 　
- **향후 계획**
  - 　


## 김승원
- **진행 상황**
  - 없음
- **향후 계획**
  - 코드 정리 및 Readme 업데이트


## 김태영 
- **진행 상황**
  - SASA 파이토치 버전 제작자(김명준, 포항공대 석사과정)와의 미팅 및 논의 (논문 리뷰)
https://github.com/leaderj1001/Stand-Alone-Self-Attention
  - 목표 설정 : Stand-Alone Self-Attention CIFAR-10 ResNet26 89.45% (파이토치 기준)
- **향후 계획**
  - SASA 파이토치 버전 수정 예정 (by 김명준)
  - 케라스 나이브 ResNet26 테스트
  - 케라스(+TF) SASA 코드 작성 (백본 ResNet26)

## 장원준
- **진행 상황**
  - 훈련소 수료
- **향후 계획**
  - newstest2013, 2014 testset에 BLEU score가 1 정도 낮게 나옴. validation 비율을 줄여 전체 데이터셋을 아예 학습해볼예정. 
  - BLEU calculate 코드 master branch에 추가.
  - 코드 리펙토링
  - notebook guide 한글/영어 버전으로 정비


## 황준원
- **진행 상황**
  - 학습 결과물에 물결이 나듯 일그러짐이 있어 학습이 돌아감을 확인. 하지만 학습 속도가 느려 정상적인 학습인지 확인이 어려움
  - gpu 사용량을 확인해 학습이 점점 느려짐을 확인. 프로파일링으로 원인 분석할 예정
  - region sampling 구현은 진행 중에 있음. 
- **향후 계획**
  - 학습 속도를 해결하고, region sampling 을 구현한 뒤 1차 학습을 시도. 
  - 학습 과정에 문제가 없다면, loss에 들어갈 term들을 추가할 예정


## 이승현
- **진행 상황**
  - CIFAR10에 대한 실험 완료
  - TF2.0으로 구현 시작. 전반적인 내용은 전부 구현했지만 성능이 잘 안나오고 있음. 확인 작업 중
- **향후 계획**
  - TF2.0 구현 완료 및 CIFAR10, CIFAR100에 대한 실험 진행.
  - 공개를 위한 코드 정리 및 milestone 정리.

## 전체 논의가 필요한 사항.
 - 밋업 준비  및 스터디 기한에 대한 논의