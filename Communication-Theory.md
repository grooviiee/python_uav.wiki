# Shannon Capacity

C  =  W log₂(1 + Signal/Noise)

..  W : 가용 [대역폭]

..  S : 수신 [신호 전력]

..  N : [잡음 전력]


## SNR 
신호 대 잡음비

SNR = Signal / Noise

## SINR 
신호 대 잡음+간섭비

SINR = Signal / (1 + Noise)

## 간섭

### 채널간 간섭 (ICI)
     - 동일 채널 간섭 (Co-channel Interference, CCI)
        . 서로 다른 지역 간의 동일 주파수 채널 간의 간섭 (이격 거리에 유의)
     - 인접 채널 간섭 (Adjacent Channel Interference, ACI)
        . 동일 지역에서 인접한 주파수 채널들 간의 간섭   (주파수 이격에 유의)

### 이동통신 셀간 간섭
     - 셀 내 간섭 (Intra-cell Interference)
        . 동일 기지국 이동단말 간에 서로 영향을 주는 간섭
           .. 例) MAI(Multi Access Interference,다중사용자간섭)
     - 셀 간 간섭 (Inter-cell Interference)
        . 주로 기지국 경계에 위치한 이동단말이 인접 기지국으로부터 받는 간섭
