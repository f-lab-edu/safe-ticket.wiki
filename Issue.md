1. GET /events/{id} api 를 요청했을 때 N+1 문제
<details>
  <summary>내용</summary>

### 공연을 조회 했을때 공연일정 정보를 같이 응답해주는 과정에서 N+1 조회 발생

- JPA의 findById(id) 사용 대신 JPQL Fetch Join을 사용하여 성능 최적화

  ```java
  @Query("SELECT e FROM Event e JOIN FETCH e.showtimes WHERE e.id = :id")
  Optional<Event> findByIdWithShowtimes(Long id);
  ```
</details>