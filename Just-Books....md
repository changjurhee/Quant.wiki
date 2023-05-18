# From Movies
## [The Monuments Men: Allied Heroes, Nazi Thieves, and the Greatest Treasure Hunt in History](https://www.amazon.com/Monuments-Men-Thieves-Greatest-Treasure/dp/0316240079) Robert M. Edsel with Bret Witter
  - At the same time Adolf Hitler was attempting to take over the western world, his armies were methodically seeking and hoarding the finest art treasures in Europe. The Fuehrer had begun cataloguing the art he planned to collect as well as the art he would destroy: "degenerate" works he despised. In a race against time, behind enemy lines, often unarmed, a special force of American and British museum directors, curators, art historians, and others, called the Monuments Men, risked their lives scouring Europe to prevent the destruction of thousands of years of culture. Focusing on the eleven-month period between D-Day and V-E Day, this fascinating account follows six Monuments Men and their impossible mission to save the world's great art from the Nazis.
  - ISBN-10 ‏ : ‎ 0316240079
  - ISBN-13 ‏ : ‎ 978-0316240079
  - https://www.metmuseum.org/toah/hd/ghnt/hd_ghnt.htm
## Hidden Figures
  - [Frenet–Serret formulas](https://en.wikipedia.org/wiki/Frenet%E2%80%93Serret_formulas) Using the [Gram–Schmidt process](https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process) : Orthogonalization algorithm, over Euclidean space coordination.

```
function [U]=gramschmidt(V)
[n,k] = size(V);
U = zeros(n,k);
U(:,1) = V(:,1)/norm(V(:,1));
for i = 2:k
    U(:,i)=V(:,i);
    for j=1:i-1
        U(:,i)=U(:,i)-(U(:,j)'*U(:,i)) * U(:,j);
    end
    U(:,i) = U(:,i)/norm(U(:,i));
end
end
```
- reference : https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process
- http://readwatchwrite.com/wp-content/uploads/2019/12/23_Screenplay_Hidden-Figures.pdf

## 비플의 NFT <Everydays: The First 5000 Days>
- NFT 정의
  - NFT는 특정 자산에 대한 고유한 소유권이다. 
    - (각기 고유성을 지니고 있어 상호 대체 불가능한 토큰, **블록체인**상의 디지털 파일, 한번 생성 되면 삭제 또는 위변조가 불가능 함.)
  - NFT는 우리가 소유하고 거래하는 생활 패턴을 근본적으로 바꿈으로써 각종 산업에 큰 변화를 가져다줄 암호화된 **토큰**이다.
  - 디지털 자산 만을 의미하지 않음.
  - Minting : 해당 자산에 대한 소유권을 토큰으로 만드는 것
- NFT 구성
  - 이더리움 블록체인에서 발행
  - 미팅되면 그 후에 디지털 장부 역할을 함.
  - 누구나 소유권을 확인이 가능함.
- 구성요소
  - 디지털 콘텐츠, 텍스트 이미지, 오디오, 비디오 등 디지털 콘텐츠 속성에 대해 설명하는 메타 데이터
- 저장 방식 : 
  - 거래내역은 NFT에 남고, 디지털 컨텐츠는 오프체인상에 저장 되는 모순이 있음.
  - 중앙집중식서버, 클라우드스토리지, IPFS 등이 사용 중임.
- NFT 붐의 이유
  - 부의효과
  - 고유의 스토리
  - 비대면 환경
  -   
