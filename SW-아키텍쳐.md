## 개요
404Error팀의 EduLink 서비스는 유지보수성과 확장성을 고려한 아키텍처를 기반으로 설계되었습니다.<br>
이를 위해 <strong>MVC(Model-View-Controller) 아키텍처</strong>와  <strong>레이어드 아키텍처(Layered Architecture)</strong>를 적용하여 역할을 명확히 분리하고, 코드의 가독성과 재사용성을 높였습니다.
***
## 1. MVC(Model-View-Controller) 아키텍처 적용
MVC 아키텍처는 프레젠테이션(화면)과 비즈니스 로직을 분리하여 유지보수를 쉽게 하고, 역할을 명확하게 하기 위해 사용됩니다.<br>
### MVC 구성 요소
| 구성 요소  | 역할                                  |
|-----------|--------------------------------------|
| **Model** | 데이터베이스와의 상호작용을 담당하는 계층 |
| **View**  | 사용자에게 UI를 제공하는 계층          |
| **Controller** | 사용자의 요청을 처리하고 응답을 반환하는 계층 |

### MVC 적용 방식
1. `Controller`: 사용자의 요청을 받아 `Service`를 호출하고, 데이터를 `View`로 전달합니다.
2. `Service`: 비즈니스 로직을 수행하며, `Repository`에서 데이터를 조회하거나 저장합니다.
3. `Repository`: 데이터베이스와 직접 상호작용하여 데이터를 관리합니다.
4. `View`: `Controller`에서 받은 데이터를 사용자에게 표시합니다.

### MVC 예제 코드

**Controller 예제**
```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/board")
public class BoardController {
    private final BoardService boardService;
    private final BaseResponseServiceImpl baseResponseService;

    @GetMapping("/read/{boardIdx}")
    public BaseResponse<Object> read(@PathVariable Long boardIdx) {
        BoardReadResponseDto response = boardService.read(boardIdx);
        return baseResponseService.getSuccessResponse(response, CommonResponseStatus.SUCCESS);
    }
}
```

**Model 예제**
```java
@Entity
public class Board {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx;
    private String title;
    private String content;
    private LocalDateTime createdDate;
    private LocalDateTime modifiedDate;
    // 0 = 공지 게시판 / 1 = 일반 게시판 /
    private int boardType;

    @OneToMany(mappedBy = "board")
    private List<Comment> comments;

    @ManyToOne
    @JoinColumn(name = "user_idx")
    private User user;

}
```

**View 예제**
```javascript
        <tbody>
          <tr 
            v-for="(post, index) in posts" 
            :key="post.id" 
          >
            <td>{{ index + 1 }}</td>
            <td>{{ post.name }}</td>
            <td>{{ post.title }}</td>
            <td>{{ post.Creationdate }}</td>
            <td>
            <router-link 
              :to="`/board/deleteboard/${post.id}`"
            >
            삭제하기
            </router-link>
            </td>
          </tr>
        </tbody>
```
***
## 2. 레이어드 아키텍처(Layered Architecture) 적용
레이어드 아키텍처는 관심사를 분리하여 각 계층이 독립적으로 동작하도록 설계하는 방식입니다.<br>
이 구조를 사용하면 유지보수성이 향상되고, 특정 레이어를 수정해도 다른 레이어에 영향을 최소화할 수 있습니다.<br>

### 레이어드 아키텍처 구성 요소
| 레이어 | 역할 |
|--------|----------------------------------|
| **Controller Layer (프레젠테이션 계층)** | 클라이언트 요청을 받고 응답을 반환 |
| **Service Layer (비즈니스 로직 계층)** | 비즈니스 로직을 처리 |
| **Repository Layer (데이터 접근 계층)** | 데이터베이스와 직접 상호작용 |

### 레이어드 아키텍처 적용 방식
1. `Controller Layer`: 사용자의 요청을 받고 `Service Layer`에 전달합니다.
2. `Service Layer`: 핵심 비즈니스 로직을 수행하고, `Repository Layer`와 상호작용합니다.
3. `Repository Layer`: 데이터베이스에서 데이터를 가져오거나 저장하는 역할을 합니다.

### 레이어드 아키텍처 예제 코드

**Controller Layer**
```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/board")
public class BoardController {
    private final BoardService boardService;
    private final BaseResponseServiceImpl baseResponseService;

    @GetMapping("/read/{boardIdx}")
    public BaseResponse<Object> read(@PathVariable Long boardIdx) {
        BoardReadResponseDto response = boardService.read(boardIdx);
        return baseResponseService.getSuccessResponse(response, CommonResponseStatus.SUCCESS);
    }
}
```

**Service Layer**
```java
@Service
@RequiredArgsConstructor
public class BoardService {
    private final BoardRepository boardRepository;
    private final BoardQueryRepository boardQueryRepository;
    public BoardReadResponseDto read(Long boardIdx) {
        if (boardIdx == null || boardIdx <= 0) {
            throw new BoardException(BoardResponseStatus.INVALID_BOARD_ID); // 유효하지 않은 ID
        }

        Board board = boardRepository.getBoardByIdx(boardIdx);
        if (board == null) {
            throw new BoardException(BoardResponseStatus.BOARD_NOT_FOUND); // 게시글 없음
        }

        return BoardReadResponseDto.from(board);
    }
}
```

**Repository Layer**
```java
public interface BoardRepository extends JpaRepository<Board, Long> {
    Board getBoardByIdx(Long boardIdx);
}
```
***
## 3. 아키텍처 선택 이유

### 유지 보수성 향상
* `Controller`, `Service`, `Repository`를 분리하여 각 계층을 독립적으로 관리할 수 있습니다.
* 변경이 필요한 경우 특정 레이어만 수정하면 되므로 수정 범위를 최소화할 수 있습니다.

### 확장성과 재사용성 증가
* 특정 기능이 변경될 때 다른 계층에 영향을 주지 않아 독립적인 유지보수 및 확장이 가능합니다.
* Service Layer에서 비즈니스 로직을 관리하여 UI(View) 변경이 있어도 로직을 수정할 필요 없이 확장이 가능합니다.

### 역할 분리를 통한 협업 효율성 증가
* 팀원 간 역할을 명확히 분리하여 협업이 쉬워집니다.
* `Controller`, `Service`, `Repository` 레이어를 나누어 개발하면서 충돌을 최소화할 수 있습니다.

***

## 4. 결론

404Error 팀의 EduLink 서비스는 유지보수성과 확장성을 고려하여 MVC 아키텍처와 레이어드 아키텍처를 적용하였습니다.

MVC 아키텍처를 적용하여 역할을 명확히 분리하고, 레이어드 아키텍처를 사용해 비즈니스 로직, 데이터 접근, 프레젠테이션을 구조적으로 구분하여 코드 가독성을 높였습니다.
이러한 구조를 통해 가독성 높은 코드, 효율적인 협업, 향후 기능 확장을 고려한 유연한 설계를 실현할 수 있습니다. 


