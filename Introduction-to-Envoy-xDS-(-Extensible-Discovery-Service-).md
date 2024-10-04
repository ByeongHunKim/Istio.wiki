# [Reference](https://jimmysong.io/en/blog/istio-delta-xds-for-envoy/#:~:text=How%20Does%20Istio%20Send%20Configurations%20to%20Envoy%20Sidecars%3F)

- xDS는 Istio와 Envoy 간의 동적 구성 시스템에서 사용되는 API들의 모음
- 각 API는 특정한 리소스의 정보를 제공
   - CDS (Cluster Discovery Service): 클러스터 구성 정보를 제공
     - Envoy가 어디로 트래픽을 전송할지에 대한 중요한 데이터를 관리
     - 서비스 메시에서 여러 서비스가 존재할 때, 각 서비스의 클러스터 정보가 필요하며, CDS는 이 정보를 Envoy에 전달
     - 클러스터 정보가 설정되지 않으면 Envoy는 트래픽을 전달할 수 없으므로, CDS는 기본적으로 모든 구성의 시작점
   - LDS (Listener Discovery Service): 리스너 설정(Envoy가 수신할 포트와 규칙) 정보를 제공
   - RDS (Route Discovery Service): 라우팅 정보, 즉 클라이언트 요청이 어떤 경로로 전달되는지에 대한 정보를 제공
   - EDS (Endpoint Discovery Service): 클러스터 내의 특정 엔드포인트 정보를 제공
     - 클러스터 내의 구체적인 엔드포인트 정보를 전달
     - 엔드포인트는 실제로 트래픽을 처리하는 대상 서버를 의미
     - 클러스터가 어디에 위치하는지 알더라도, 해당 클러스터 내에 어떤 엔드포인트가 있는지 모르면 정확한 트래픽 전송이 어렵기 때문에, EDS는 동적으로 변경되는 엔드포인트 정보를 Envoy에 제공함
   - ADS는 (Aggregated Discovery Service) : xDS API의 상위 레이어로, 여러 xDS API 요청을 하나의 스트림으로 묶어서 전송
     - Envoy는 CDS, LDS, RDS, EDS와 같은 여러 리소스 정보를 각각 개별적으로 요청하는 대신, ADS를 통해 한 번에 요청하고 받을 수 있음
     - 이를 통해 통신 효율성을 높이고, 다수의 구성 정보를 통합해서 전송함으로써 네트워크 오버헤드를 줄임

---

## 리마인드

- xDS API는 Envoy가 네트워크 설정에 필요한 각종 리소스 정보를 개별적으로 처리하는 서비스
- ADS는 이러한 xDS API들을 하나의 요청으로 통합해, 복잡한 네트워크 환경에서도 각 리소스 정보를 쉽게 관리하고 전달할 수 있도록 만든 통합형 서비스
- xDS는 개별 API들의 묶음으로, ADS는 그 묶음을 효율적으로 관리하고 전송하기 위한 집약적 통신 방식이라고 볼 수 있음
