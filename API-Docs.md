# API 명세

## 예매 가능한 티켓 조회

- **URL**: `/tickets/showtimes/{id}`
- **Method**: `GET`
- **Response**:
    ```json
    {
        "ticketIds": [1, 2, 3, ...]
    }
    ```

## 티켓 예약

- **URL**: `/tickets/reservations`
- **Method**: `PUT`
- **Request**:
    ```json
    {
        "userId": 13,
        "showtimeId": 1,
        "ticketIds": [1, 3]
    }
    ```

- **Response**:
    ```json
    {
        "userId": 13,
        "showtimeId": 1,
        "ticketIds": [1, 3]
    }
    ```

## 주문

- **URL**: `/orders`
- **Method**: `POST`
- **Request**:
    ```json
    {
        "userId": 13,
        "showtimeId": 1,
        "ticketIds": [1, 3]
    }
    ```

- **Response**:
    ```json
    {
        "orderId": 1,
        "userId": 13,
        "amount": 100000,
        "ticketIds": [1, 3],
        "status": "PENDING"
    }
    ```