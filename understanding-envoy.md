# [Reference-envoy 구조와 내부 컴포넌트 동작 원리](https://cla9.tistory.com/191)

<img width="1051" alt="image" src="https://github.com/user-attachments/assets/931738d1-6b7c-4b06-93cf-aaf822d0ca70">
<img width="1088" alt="image" src="https://github.com/user-attachments/assets/66b340f3-663e-43f4-a24d-b179d0c64839">
<img width="1173" alt="image" src="https://github.com/user-attachments/assets/526ad91e-0169-40d4-9cd8-ddabd6940959">
<img width="1153" alt="image" src="https://github.com/user-attachments/assets/701d4e6c-eea6-4198-9cdb-9e3e91876fcb">
<img width="1013" alt="image" src="https://github.com/user-attachments/assets/32409f1b-b778-475d-9f5d-c2cdd266605a">
<img width="1121" alt="image" src="https://github.com/user-attachments/assets/119e31dc-cd35-4419-bec3-1f071c0c62e0">
<img width="973" alt="image" src="https://github.com/user-attachments/assets/0eb7fb69-2367-4f92-8fec-5170b19ddb46">
<img width="1462" alt="image" src="https://github.com/user-attachments/assets/d0020ce7-dcbd-4784-9260-c9b18dbf20e7">

* Listener에 구성된 address와 port에 상응하는 요청이 들어오면, Listener 내부적으로 Listener Filters로 전달합니다.
* Listener Filters를 순회하면서 Connection Metadata를 조작하고 이후 Network Filters로 전달합니다.
* Filter Chains(Network Filters)를 순회하면서 사용자 요청을 처리하는데 적합한 Filter를 찾고 해당 Filter가 요청을 처리합니다.
   * (※ 위 예제에서는 HTTP 요청이 들어왔음을 가정했으므로 HTTP Connection Manager가 이를 담당합니다.)
* HTTP Connection Manager 내부에 있는 Sub Filters를 순회합니다.
* L7 필터 마지막에 위치한 Router Filter는 사용자의 Routing Path 요청과 적합한 Cluster를 찾고 해당 Cluster에게 트래픽을 Forwarding 하는 역할을 수행합니다. 
* Cluster는 내부에 설정된 로드밸런싱 정책등을 고려하여 적합한 Endpoint를 선정하며, 해당 Endpoint에 매칭되는 Service로 트래픽이 전달됩니다.


이를 바탕으로 cluster에서 실습을 진행하여 특정 namespace에 설정되어있는 xDS API들 ( LDS, RDS, CDS, EDS ) 의 구성을 확인하였고 [이슈](https://github.com/ByeongHunKim/Cloudclub-istio-skyline/issues/3#issuecomment-2415786015)에 기록해두었음.
