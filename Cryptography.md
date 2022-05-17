# Cryptology
- Kryptos
- Cryptology, Cryptography, Cryptoanalysis
- 기밀성, 무결성, 인증, 부인방지
# 대칭키 암호
- 특징
- 스트림 암호(LFSR), 
- 블록암호(DES, AES, 3DES, SEED)
  - confusion : substitution (DES, AES)
  - diffusion : transposition/permutation (DES)
- 운영 모드
  - 암호화하고자 하는 평문이 블록 암호 알고리즘의 블록 길이로 처리된다고 만은 할 수 없음. 블록 간의 연간관계를 추가하는 방법.
  - ECB (Electronic Codebook) : 반드시 사용하면 안되는 모드
  - CBC (Cipher Block Chaining) : (사용) TLS 에서 주로 운영 중임. 
  - CFB (Cipher Feedback) : 스트림 암호처럼 사용 가능 
  - OFB (Output Feedback) : 스트림 암호처럼 사용 가능 
  - CTR (Counter) : Nounce 초기값 (사용)
  - GCM 
- 대칭키 암호의 보안 강도
  - 보안 강도 : 취약성을 찾기 위한 계산량
  - 해독 시간
    - 양자 컴퓨팅 시대에도 해독에 시간이 걸린다고 함. 특히, 대칭키 방식의 경우에 말이다. 하지만, 공개키 (RSA, ECC) 등은 해독 된다고 함. 
# 공개키 암호
- 특징
- reference
  - [Mathematics of Cryptography](https://youtu.be/uNzaMrcuTM0)
  - http://gauss.ececs.uc.edu/Project4/Math/math.pdf
  - https://youtu.be/xw9FajGdmh8
  - https://www.taylorfrancis.com/books/mono/10.1201/9781351664110/introduction-number-theory-cryptography-james-kraft-lawrence-washington 
- 기초 정수론
  - 모듈러연산
  - 합동
  - 집합
  - 역원, 항등원
  - 오일러함수
  - 오일러정리
  - GCD
  - Extended GCD
- RSA, ECC 암호 알고리즘
  - [ECC(Doubling)](https://github.com/changjurhee/Quant/wiki/ECC-Doubling)
- Diffie-Hellman 키 분배 프로토콜
- 공개키 암호의 보안강도
# 해쉬함수, 전자서명
- 해쉬함수의 특징 및 종류
- 메시지 인증코드
- 전자서명의 특징 및 종류
# 인증
- 인증서
- 공개키 기반 구조 (PKI)
- SSL/TLS
# ECC (Elliptic Curves Cryptography), ECDH, ECDSA

| Name | Application |
|---|---|
|TLS (Transport Layer Security) | HTTPs|
|SSH (Security SHell) | Remote Control|
| PGP (Pretty Good Privacy) | e-mail |
| Cryptocurrencies | Bitcoin |

# Reference
- http://slidesplayer.org/slide/11329530
- https://ko.wikipedia.org/wiki/타원곡선_암호#공개_소스
