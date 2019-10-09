# Members - Paper
- [이승현 - Variational Information Distillation for Knowledge Transfer](http://openaccess.thecvf.com/content_CVPR_2019/papers/Ahn_Variational_Information_Distillation_for_Knowledge_Transfer_CVPR_2019_paper.pdf)
- [권성일 - Relation Networks for Object Detection](http://openaccess.thecvf.com/content_cvpr_2018/papers/Hu_Relation_Networks_for_CVPR_2018_paper.pdf)
- [김경선 - Revisiting Local Descriptor based Image-to-Class Measure for Few-shot Learning](http://openaccess.thecvf.com/content_CVPR_2019/papers/Li_Revisiting_Local_Descriptor_Based_Image-To-Class_Measure_for_Few-Shot_Learning_CVPR_2019_paper.pdf)
- [김승원 - Striving for Simplicity in Off-policy Deep Reinforcement Learning](https://arxiv.org/abs/1907.04543)
- [김태영 - Stand-Alone Self-Attention in Vision Models](https://arxiv.org/abs/1906.05909)
- [장원준 - Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)
- [황준원 - Style Transfer by Relaxed Optimal Transport and Self-Similarity](https://github.com/nuxlear/STROTSS-keras)

# RP12 Study Tensorflow 주간 회의 2019-09-02
## 권성일
- **진행 상황**
  - 코드가 복잡하고 난잡하기 때문에 처음부터 다 만들고 있는 중
- **향후 계획**
  - backbone network인 ResNet 기반 Faster-RCNN을 구현하기 위해 먼저 ResNet을 ImageNet으로 training. 현재 Faster-RCNN 구현 중에 있음.

## 김경선
- **진행 상황**
  - pytorch 구현 버전이 있어서 tensorflow로 번역 중. Pytorch로 된 코드를 이해했으나 이를 바로 Tensorflow로 바꿀 수 없기 때문에 문제를 겪고 있음 

## 김태영
- **진행 상황**
  - Sequence to Sequence을 위한 attention model을 먼저 구현 중 해당 작업이 완료되면 이를 공개 및 본 목적인 stand-alone self-attention으로 넘어갈 계획. Pytorch 코드가 공개되어 있지만 아직 확인을 안 해봤음.

## 이승현
- **진행 상황**
  - 현재 전반적인 코드가 전부 구현이 완료됨. 하지만 구현된 코드로 학습한 student, teacher network가 논문에 나와있는 성능보다 매우 높은 성능을 보이고 있음.
- **향후 계획**
  - hyper-parameter 등 다양한 변수를 확인하여 유사한 성능을 보이도록 하는 것이 목표.

## 장원준
- **진행 상황**
  - TF2.0 rc0를 이용하여 기본적인 골자는 전부 완성. 2.0이다보니 제대로 돌아가는 지 확인해볼 예정
- **향후 계획**
  - overfitting부터 시작할 계획이며 차후 본격적으로 학습을 시도할 계획.

## 황준원
- **진행 상황**
  - 현재 논문 리뷰가 전부 끝났지만 아직 Pytorch 코드를 Tensorflow로 번역하는 단계는 아님.

## 모든 스터디원과 논의할 사항
- 논문 리뷰를 각자 레포에 올리기
- 다른 구현체가 이미 있는 경우 공유 깃허브에 올려서 확인할 수 있도록 하기
- 회의록 작성 플랫폼 정하기
  -    Git wiki
  -    Google Doc
  -    회의록을 디스코드로 적은 다음 한 명이 문서화로
- 전체 회의에서 코드 리뷰를 간단하게 하는 것을 어떨 지?

# RP12 Study Tensorflow 주간 회의 2019-09-09
## 권성일
- **진행 상황**
  - backbone - fast RCNN(backbone resnet (101 layer)). resnet 101layer 성능 이슈가 있어 계속 진행중.
  - ground truth 를 rcnn에 맞게 처리하는것에서 어려움이 있음. 일단 resnet 먼저 구현.
  - 논문구현 - 어느정도 잘 되었음. PPT로 발표 자료 만드는중.

## 김승원
- **진행 상황**
  - nature DQN - Atari Pong env 에서 실행해봄 -> 퍼포먼스가 좋지 않음. gym env 설정 align이 안되어있던것이 문제였음. 해당 환경 다시 설정하는중.
- **향후 계획**
  - distributional algorithm - C51 구현중.

## 김태영
- **진행 상황**
  - Stand Alone Self Attention 파이토치 버전 실행시켜봄
  - 케라스 공식 예제 중 resnet 사용 소스 실행시켜봄
  - 케라스 공식 예제 seq2seq에 attention 시켜봄 (문자단위)
  - Stand Alone Self Attention의 전신이 Attention Augmented Convolutions 논문임을 확인
  - Attention Augmented Convolutions 케라스 버전 소스 확보
- **향후 계획**
  - 케라스 공식 예제 seq2seq에 단어 임베딩을 적용한 모델에 attention 시킴
  - NLP에서 Self-Attention 구현해볼 예정
  - Attention Augmented Convolution 케라스 버전 분석
  - 케라스 공식 예제 resnet에서 conv대신 attention를 삽입해서 성능비교 할 예정

## 장원준
- **진행 상황**
  - single gpu로 loss가 어느정도 깍이는것은 확인. 근데 colab의 single gpu로는 학습이 매우 느림. 일단 multi gpu 를 해볼 생각중.
  - tf2.0 multi gpu example이 별로 없어서 계속 찾아보는중.
  - 아직 데이터 사이언스 업계에서 종사중이 아니라 다른 업종이라 GPU 지원을 못받아서 GCP email 돌려막기로 GCP 크레딧으로 해볼 생각중. 오늘 학습 환경 세팅 끝.
  - 질문사항. tf.keras.preprocessing.text.Tokenizer 로 tokenizing 하였고, tokenizer.sequences_to_texts method로 결과를 뽑아보려했음.
  - dataset에서 tensor를 뽑아서 넣으면 아래 오류가 발생. 최근 비슷한 에러 메세지가 github issue 등록됬었는데 버그인지 아닌지 모르겠음.
  - .numpy() 로 numpy로 변환해서 입력하면 잘 되지만 연산이 느려서 살짝 불만이긴함. (마지막 evalutation 구간에서 발생한 이슈였어서 학습 속도에는 크게 영향 X)
  - tensorflow/tensorflow#32139 : Tensor is unhashable if Tensor equality is enabled. Instead, use tensor.experimental_ref()
  - 결론
  - 오류 아니고 keras 의 전처리는 numpy로 처리되서 올바른 연산임.

## 이승현
- **진행 상황**
  - 저자의 코드를 발견! 그런데 논문에 서술한 내용과 다른 부분이 있기도하고 논문 reproducing이기 때문에 참고하지 않을 예정
  - 논문의 성능과 유사하게 되도록 논문에서 설명한, 고정된 내용을 제외하고 이것 저것 바꿔서 성능을 떨어트림. 하지만 sample 수가 많은 경우는 성능이 더 좋고 적은 경우는 약간 떨어지는 것으로 확인
  - 비교 기법에 대한 실험 결과 대부분 완성.
  - VID 저자의 비교 기법에 대한 실험이 마음에 안 듬… 따라서 논문의 방식을 따르지 않고 각 기법의 원저자의 방식을 따르되 hyper-parameter만 조정하는 것으로 실험 중.
- **향후 계획**
  - 학회 일정 참석 후 VID에 대한 코드 검증 및 성능 확인.

## 전체 논의가 필요한 사항.
- **논의점**
  - google docs file 관리
  - Google docs 로 정리하는것 OK. but file 관리는 어떻게 해야할지 논의가 필요해보임.
  - 첫 회의는 개인 계정으로 생성 후 공유하는형식으로 하여서 관리하기 힘들어보임.
  - 회의 문서 양식
    - 일단 진행자 - 진행 상황 - 계획 - 질문 형식으로 대부분 진행중인데, 아예 양식을 만들어서 진행하는것은 어떨까합니다.


# RP12 Study Tensorflow 주간 회의 2019-09-16
## 권성일

## 김경선
- **진행 상황**
  - 자소서 작성으로 진행사항이 없습니다 
- **향후 계획**
  - 현재 구현이 gpu 기본사용으로 작성된 코드
  - Gpu 사용 환경이 당분간 안될 것 같아서(연구실 이사) 온라인 gpu 사용법 봐야할 듯
  - 2.0 으로 구현 시작
  - 스피드업 필요

## 김승원
- **진행 상황**
  - Vanilla DQN gym 환경을 nature DQN(Minh et al. 2015)의 환경과 align해서 Atari Pong실험: performance 검증 완료
  - Distributional RL algorithm(C51, QR-DQN) 및 Ensemble DQN, Random Ensemble Model DQN 기본 코드 구현완료
  - 현재 C51 알고리즘 online 환경에서 performance evaluation 진행 중
- **향후 계획**
  - C51 performance 검증을 끝내고 남은 알고리즘(QR-DQN, ensemble DQN, REM DQN) 차례로 online setting에서 performance 검증 예정
  - 현재 RTX 2070 하나로 트레이닝 중이라 간단한 Atari Pong 환경에서 모든 알고리즘 검증이 끝난 뒤 gcloud tesla P100 이용해서 offline setting 실험 예정

## 김태영
- **진행 상황**
  - Keras Attention Mechanism 소스 테스트 및 분석 : https://github.com/philipperemy/keras-attention-mechanism
  - Dense (attention 2D block) 예제 분석
  - LSTM, GRU (attention 3D block) 예제 분석
- **향후 계획**
  - 케라스 공식 예제 seq2seq에 단어 임베딩을 적용한 모델에 attention 시킴
  - NLP에서 Self-Attention 구현해볼 예정
  - Attention Augmented Convolution 케라스 버전 분석
  - 케라스 공식 예제 resnet에서 conv대신 attention를 삽입해서 성능비교 할 예정

## 장원준
- **진행 상황**
  - multi gpu 로 학습 되는것 확인. 속도 채크해볼예정. multi gpu 로 학습 일단 진행 완료
  - evaluation 진행중에, 전처리를 잘못했다는것을 뒤늦게 알아챔. 논문에서 bpe로 전처리 했다 했는데 word 단위로 전처리해버림. unk 
  - token 이 너무 많이 발생하는 현상에서 발견.
- **향후 계획**
  - bpe로 전처리 변경
  - multi gpu 환경이 정말 빨라지는지 속도 측정해볼 예정.
  - 만약 잘 된다면 multi worker - multi gpu 환경도 도전해볼 예정
  - 만약 안된다면 multi gpu 에서 어떤 설정을 해줘야할지 삽질해볼 예정.

## 황준원
- **진행 상황**
  - 논문 리뷰 methodology 파트까지 끝냄. 
  - 나머지 파트는 구현과 함께 병행할 예정
  - 케라스로 구현 시작
  - Pytorch 구현체 구조 얼추 이해했고 Keras 코드로 옮기기 시작
  - 모델 학습과 추론이 iterative하기 때문에, 해당 로직부터 구현하면서 세부 구현으로 들어갈 예정
  - 현재 laplacian pyramid 구현됨
  - 스피드업 필요

## 이승현
- **진행 상황**
  - 학회 참여로 진행 사항 없음
- **향후 계획**
  - 비교 기법에 대한 실험 완료 및 VID 검증 시작

## 전체 논의가 필요한 사항.
  - 논문 리뷰 일정 정하기
  - 모각코를 하는 것도 좋음 → 각자 원할 때 공지나 모임글을 올려서 모이기

# RP12 Study Tensorflow 주간 회의 2019-09-30
## 권성일
- **진행 상황**
  - backbone network(Faster RCNN) 구현 및 학습 중
    - Resnet 구현 및 imagenet 으로 학습 완료
    - Region Proposal Network 구현 완료
    - COCO2017 dataset 으로 학습 중
    - Batch size 1 이라서 오랜 시간 소요 예상
  - Region of Interest
    - 구현 완료
    - RPN 학습 완료 후 학습 가능
- **향후 계획**
  - 금주 내로 마일 스톤 정리 및 논문 리뷰 올리기 

## 김경선
- **진행 상황**
  - Globla & Local 중 Local descriptor 부 문 처리중
- **향후 계획**
  - 마일스톤 정리 및 논문 리뷰 문서화 완료

## 김승원
- **진행 상황**
  - Online C51 및 QR DQN 을 Atari Pong 환경에서 evaluation 하여 성능 검증(기존 논문과 유사한 performance 확인)
  - 기존에 짜놓은 코드를 모듈별 분리, 가독성 좋게 다시 정리 진행 중 
  - 논문 리뷰 초안 작성 완료
- **향후 계획**
  - Offline 환경에서 기존 알고리즘(DQN, C51, QR DQN) + REM 및 Ensemble DQN evaluation 진행 예정
  - 논문 리뷰 1~2 회 정도 보완, 수정 후 업로드 및 github milestone 정리 예정

## 김태영
- **진행 상황**
  - 전신 논문인 Attention Augmented Convolutional Networks 리뷰
  - Attention Augmented Convolutional Networks의 Pytorch 및 TF 소스코드 확보
- **향후 계획**
  - Attention Augmented Convolutional Networks의 TF 소스코드 분석
  - Attention Augmented Convolutional Networks와 Stand-Alone Self-Attention in Vision Models 차이 확인

## 장원준
- **진행 상황**
  - BPE 로 전처리 변경중
  - Data pipeline 부분 전체 코드를 rewriting 하는중.
  - Train data pipeline 수정 완료
  - Evaluation data pipeline 수정중
- **향후 계획**
  - Data pipeline 전체 rewriting 이 끝난 후 학습을 돌릴 예정.
  - Validation set으로 BLEU score측정하는 코드 추가
  - Commit history 정리

## 황준원
- **진행 상황**
  - 공연과 강의 준비로 인해 진도를 나가지 못함. 
- **향후 계획**
  - 10/5까지 마일스톤 & 커밋 정리 및 논문 리뷰 완성
  - 빠르게 기본 모델과 inference 코드를 완성해 돌려보는 걸 먼저 하고, 이후 학습 코드를 붙여 들어갈 예정

## 이승현
- **진행 상황**
  - VID 구현 완료 및 유의미한 성능 향상 확인
  - 초기 결과를 얻기 위해 sampled cifar10에 대한 실험 진행
- **향후 계획**
  - 논문과 유사한 성능이 나오도록 hyper-parameter 조정 (reproducing)


## 논의 사항
  - 코드 리뷰 팀 짜기
  - 김태영 님, 황준원 님은 케라스 유저라 한 팀
  - 나머지는 우선 자발적으로 지원한 후 너무 겹치면 랜덤을 돌리는 방향으로
  - 원하는 코드가 있다면 팀장 (이승현)에게 개인 메시지 보내기
