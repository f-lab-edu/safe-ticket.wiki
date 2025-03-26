1. GET /events/{id} api 를 요청했을 때 N+1 문제
<details>
  <summary>해결방법</summary>

### 공연을 조회 했을때 공연일정 정보를 같이 응답해주는 과정에서 N+1 조회 발생

- JPA의 findById(id) 사용 대신 JPQL Fetch Join을 사용하여 성능 최적화

  ```java
  @Query("SELECT e FROM Event e JOIN FETCH e.showtimes WHERE e.id = :id")
  Optional<Event> findByIdWithShowtimes(Long id);
  ```
</details>


2. 티켓 예매에서 발생하는 동시성 문제
<details>
  <summary>해결방법</summary>

### 티켓 예매시 동시에 여러 사용자가 같은 좌석을 예매할 경우

- 비관적 잠금과 낙관적 잠금에서 동시에 대규모 트래픽이 발생한다는 상황을 가정하여 비관적 잠금을 채택
  ```java
  @Lock(LockModeType.PESSIMISTIC_WRITE)
  @Query(value = "SELECT * FROM ticket WHERE ticket_id IN (:ticketIds) AND status = 'AVAILABLE'")
  List<Ticket> findAvailableTicketsWithLock(@Param("ticketIds") List<Long> ticketIds);
  ```
- 비관적 잠금은 잠김이 해제될 때 까지 대기하는 문제 발생 (티켓 예매 서비스상 대기하지 않고 바로 예외 처리하도록 nativeQuery를 사용하여 수정)
  ```java
  @Query(value = "SELECT * FROM ticket WHERE ticket_id IN (:ticketIds) AND status = 'AVAILABLE' FOR UPDATE NOWAIT", nativeQuery = true)
  List<Ticket> findAvailableTicketsWithLock(@Param("ticketIds") List<Long> ticketIds);
  ```
- [잠금 Github](https://github.com/gominnam/dev-knowledge-hub/blob/main/spring-notes/lock.md)
</details>


3. 대용량 트래픽으로 인한 서버 과열문제
<details>
  <summary>해결방법</summary>

### AWS ALB(로드밸런싱)을 설정하여 복수의 서버에 트래픽 분산

- AWS Application Load Balancer(ALB)를 사용하여 트래픽을 여러 서버에 고르게 분산하였습니다.
- ALB는 트래픽 양에 따라 자동으로 확장 및 축소할 수 있어 대용량 트래픽 상황에서도 안정적인 서비스 제공이 가능합니다.
- [로드밸런서 Github](https://github.com/gominnam/dev-knowledge-hub/blob/main/project-document/safe-ticket/loadbalancer.md)

</details>
