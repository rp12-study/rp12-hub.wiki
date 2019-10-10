# RP12 - Pytorch Team.

* **Member & Paper**
  * [김의연](https://github.com/Euiyeon-Kim) - [DLOW: Domain Flow for Adaptation and Generalization](https://arxiv.org/pdf/1812.05418.pdf)
  * [남기현](https://github.com/DevKiHyun) - [Image Super Resolution by Neural Texture Transfer](https://arxiv.org/abs/1903.00834)
  * [양기창](https://github.com/jason9693) - [Music Transformer](https://arxiv.org/abs/1809.04281)
  * [옥찬호](https://github.com/utilForever) - [Improving Hearthstone AI by Combining MCTS and Supervised Learning Algorithms](https://arxiv.org/pdf/1808.04794.pdf)
  * [조성만](https://github.com/ChoSungMan) - [Decoupled Networks](https://arxiv.org/pdf/1804.08071.pdf), [RegularFace](http://openaccess.thecvf.com/content_CVPR_2019/papers/Zhao_RegularFace_Deep_Face_Recognition_via_Exclusive_Regularization_CVPR_2019_paper.pdf), [ArcFace](https://arxiv.org/pdf/1801.07698.pdf)



## 2019. 10. 02 - 3차 미팅

### 개인별 진행 내용 및 이슈 정리

* **김의연**

  * 진행내용
    * 학습 결과 확인 및 논문 리뷰 완료
      ![img](https://lh5.googleusercontent.com/o6IuUtGPRncq3az3Lnzp8FVUZROm5CbqPf2-eg4RowyAVOAtMsJkAJOYEyiTRhL5a6BucRmjV7z8KqaL4J-wvkuWWviBWNGrfndGZGt0XN5hxGuo1oeElLcYC3ZwbrkkOh5KDs4M)
  * 이슈
    * 구현을 위한 상세한 정보가 부족함. 이미지를 통째로 넣는 것인지, patch단위로 넣는 것인지에 대한 정보가 없는 상태. 이미지를 통째로 넣어서 학습을 진행한 결과 위의 그림처럼 결과가 좋지 않았음. 이미지를 patch 단위로 잘라서 학습을 시켜볼 예정. (patch 단위로 입력하는 이유 ? —> 실제 generative 모델 구현체들이 이미지를 patch 단위로 넣는 형태로 구현이 많이 되어있어서)
      * (남기현) patch 단위로 적용하는 것이 의미가 있을지 의문이다.
      * (조성만) curriculum learning 방식을 채택해보면 좋을 것 같다. 
        

* **남기현**

  * 진행내용
    * 데이터셋 파이프라인 작업 완료.
    * 파이토치 데이터셋 클래스에 맞추어 데이터셋 파이프라인을 변경중.
    * 주말까지 모델 작성 예정.
      
  * 이슈
    * 이슈 없음.
      

* **양기창** (태풍으로 인한 비행기 결항으로 불참)

  * 진행내용
  * 이슈
    

* **조성만**

  * 진행내용

    * Regularface 에서 loss가 수렴하지 않는 문제 해결 완료.
      (scale 파라미터를 training dataset에 맞게 잘 설정해주어야 함.)
    * 아래 이슈가 해결되면 Decouple Network 구현을 진행할 예정.
      

  * 이슈

    * CASIA WebFace 데이터셋으로만 학습을 진행했을 때, Test 정확도가 향상하지 않는 문제가 발생하여, 문제 해결중.

      (Threshold 조절하는 부분에서 문제가 있는 것 같다고 판단됨.)

      <img src="https://lh6.googleusercontent.com/8aXERi5XS1qMN4hUD_kj7oADyDXddVq7DEaYa6m2zOBp5HLqASj-EnhnuqsCxBh3G-wn9Lr9wB1uU9AQEnB4bhZEQk3nbQgFkxrLnWkqOu-ShTdLSnsYi3RwVh3qIKe8tz7PuGwy" width="350" height="150">

### 전체 이슈

* 논문 리뷰 (~10/5) : 각자 레포에 PDF 형태로 업로드하고, 링크 위치를 RP-12hub wiki에 첨부하는 형태로 결정.



## 2019. 09. 18 - 2차 미팅

### 개인별 진행 내용 및 이슈 정리

* **김의연**
  * 진행 내용
    * 로깅, 모델 저장 및 로딩기능 등 유틸리티 함수 구현 완료
  * 이슈
    * CycleGAN 학습 중 아래와 같은 에러 발생
      <img src ="https://lh3.googleusercontent.com/G7EZ9peHBMpMUH5WOhqiMzNuo5Frc5M2xEExX33ANW7URUC3OCAJDZnSiUQKLjniF6KCdBfkoRU9GtT-Fq3Sqd5A2bBtcSbY06FF1vLnncJsxHaIfLNaL5I-vR-XXcfs_UBO53fX" >
      * (남기현) multi-gpu 를 활용하면서 발생하는 문제일 수 있을 것 같다. 만약 서버를 공용으로 사용한다면 다른 사람이 프로세스를 죽이는 걸수도 있을 것 같다. 
      * (조성만, 양기창) 다른 사람이 프로세스를 죽이는 것이 맞는 것 같다. 
* **양기창**
  * 진행 내용
    * 크게 변화된 부분은 없음. 코드를 부분 부분 수정하였음. 
      
  * 이슈
    * 데이터 파이프라이닝을 계속 .pickle을 사용할 것인지 ?
      * (양기창) pickle 을 사용하면, TF, Pytorch 모두에서 접근이 쉬워질 것 같은 장점이 있음.
      * (남기현) 세부적인 구현 방향에 대해서는 기창님이 편하게 정해주시면 될 것 같음. 
    * pycharm을 활용한 원격서버접속시 typehint 가 보이지 않는 문제점 발생.
      * (양기창) ensorflow 는 정상적으로 작동, Pytorch만 오류 발생. 
      * (양기창) 이슈가 지난번 PytorchKR 커뮤니티에서도 언급된 것 같은데, 해결방향에 대해서는 아직 나온것이 없는 것 같아 보임. 
* **옥찬호**
  * 진행 내용
    * 학습용 데이터를 만드는 작업 진행중. 
      
  * 이슈
    * 학습용 데이터를 만드는 과정에서 Hash id가 같은 보드가 생성되는 문제가 발생함.
      * (옥찬호) 멀티쓰레드에서 동작하는 부분이라, 디버깅에 시간이 오래 걸릴 것 같음. 
      * (옥찬호) 하스스톤 게임 로직이 복잡하여, 문제가 발생하는 것 일수도 있음. 
        
* **조성만** 
  * 진행 내용
    * 전체 형태 구성 완료.
    * 부분부분 이상한 이슈 해결중.
  * 이슈
    * 학습시 training loss 가 수렴하지 않는 문제가 발생하고 있음. 
      * (조성만) local minimum 문제 같아서 하이퍼 파라미터를 수정하며 실험 진행중.
    * Decoupled Networks 구현시, kernel의 weight가 업데이트 안되는 문제가 발생.
      * (조성만) Torch.nn 패키지 안에서 처리가 되는 형태가 아니고, Torch.nn.functional에서 함수를 가져와서 Conv2d 같은 함수를 직접 만들다 보니 optimizer가 업데이트 못하는 부분이 발생하는 것 같음. 자세한 부분은 조금 더 살펴봐야할 것 같음.
      * (조성만) ArcFace, RegularFace 의 이슈를 해결하고 작업을 진행할 예정
      * (남기현) 이 부분은 크게 어려운 문제는 아닌 것 같으니, 여유를 갖고 해결해주셔도 될 것 같다. 



### 전체 이슈

* 커뮤니티에 어떻게 공유할 것인지 ?
  * (남기현) 개인당 10분정도의 영상클립을 만들어서 공유하는 것은 어떨지 ?
    * (양기창) 부분부분 영상을 공유하는 것은 의미가 없을 것 같다. 논문리뷰에서 1번, 코드가 완성된 이후에 1번 공유를 하면 좋을 것 같다. 
    * 자세한 방향은 추후 논의 하기로 결정.
      
* 전체 회의에서의 안건
  * 전체 회의를 다음주에 진행하는 것이 가능한지 ?
    * (전원 동의)
  * 논문 리뷰 일정 설정
    * 최종적으로 PDF 형태로 변경하여, 깃헙에 업로드하는 형태로 하는 것이 좋을 것 같다. 



## 2019. 09. 04 - 1차 미팅

### TF, Keras 팀 회의 내용 리뷰

* 논문 리뷰에 대하여 
  * 논문에 대한 대략적인 정리 형태로만 되면 좋을 것 같음.
  * 형태를 어떻게 가져갈 것인지에 대한 논의가 필요함.
    * .md 형태로 깃헙에 업로드할 경우, 수식이 깨지는 경우가 발생함.
    * 인라인 수식을 입력하기 힘든경우가 많이 발생함.
    * PDF 형태로 결정하면, 수식이 깨지지 않는 형태로 업로드 가능할 것 같음.
      
* 다른 구현체가 이미 있는 경우 공유 깃허브에 올려서 확인이 가능한 형태로 하는 것은 어떤지 ?
  * 전원 동의
    
* 회의록 작성 플랫폼 결정
  * Google Docs가 제일 좋을 것 같다고 생각됨.
    
* 전체회의에서 코드 리뷰를 해야하는지 ?
  * (조성만) 코드리뷰를 어느정도 수준까지 할 것인지에 대하여 설정이 필요할 것 같음. 현재 너무 추상적임.
  * (양기창) 사람이 너무 많아서 오래걸릴 수 있을 것 같음.
  * (옥찬호) 개인마다 코드의 양이 달라 차이가 발생할 수 있음. 
    * 개인적으로 작업한 코드가 3만줄이 넘어가서, 다른분들의 코드리뷰가 힘들 것으로 생각됨.
  * (남기현) 각 팀 안에서 리뷰를 하는 것이 조금 더 좋을 것 같다고 생각됨. (팀 내부에서 페어형태로 진행)
  * (남기현) 코드리뷰도 별도의 보고형태로 가져갈 것인지 논의 필요



### 팀 회의의 방향성에 대한 논의

* 개인별 진행 내용 및 이슈 정리 —> OK
* 추가사항 있으면 정리.
* 서로의 논문에 대한 이해가 필요함. —> 논문 리뷰를 보고 파악하기.
* 이슈를 논의할 때, 어떤 부분에서 이슈인지까지 구체적으로 논의 필요.
  * (양기창) 커밋링크 기반으로 이슈를 서로 논의하면 좋을 것 같음.



### 개인별 진행 내용

* **김의연**
  * 진행 내용
    * Pytorch 기반으로 CycleGAN 구현 완료.
  * 이슈
    * 없음.
      
* **남기현**
  * 진행 내용
    * 모델부분 파악 완료
      * 구현상 모델안에서 feature끼리 행렬 연산을 처리해야해서, 이 부분이 시간이 걸릴 것 같음.
      * 데이터 전처리 파악중
      * 파이토치 공부 진행중
  * 이슈
    * 다음주 출국일정이 있음.
      
* **양기창** 
  * 진행 내용
    * TF code (2.0)을 Pytorch 코드로 변환하는 작업 진행중.
  * 이슈
    * Pytorch 내부 모듈을 사용할지, 텐서연산을 직접 만들지에 대해서 고민중.
      (텐서연산을 직접 만들면, 트랜스포머에 대한 직관적인 이해가 조금 더 좋을 것 같음)
* **옥찬호**
  * 진행 내용
    * MCTS 는 어느정도 구현이 완료되어있던 상태임.
    * MCTS, Pytorch 설계과정에서 충돌이 발생해서 설계를 다시하는 작업을 진행하고 있음.
      
  * 이슈
    * Pytorch와 MCTS를 연동하는 과정에서 어려움이 있음.
      
* **조성만** 
  * 진행 내용
    * 전체적인 프레임워크 형태로 구성 완료.
  * 이슈
    * 없음.