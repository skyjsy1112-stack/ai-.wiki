
***
**실습 1: claude 기본 사용법**

***
> **step 2: 첫 대화**

***

<img width="815" height="949" alt="스크린샷 2026-04-18 174003" src="https://github.com/user-attachments/assets/99851e23-3711-43d5-b765-4d1a55855544" />


***
> **step 3: week 5원칙 적용**

***
프롬프트 5대 원칙 
1.명확하게 
2.구체적으로
3.맥락 제공
4.역할 부여
5.예시제공

프롬프트 5대원칙을 잘지키고 있는것으로 보여진다


***
실습 2: 긴 문서 분석
***
> **step 1,2 pdf문서 업로드 및 문서 요약 요청**
<img width="783" height="841" alt="스크린샷 2026-04-18 180454" src="https://github.com/user-attachments/assets/6fffc317-6b77-4335-822a-cb9b8bfb1ab9" />
<img width="731" height="874" alt="스크린샷 2026-04-18 180502" src="https://github.com/user-attachments/assets/a4d80601-d407-4a2e-8582-aece42d15449" />

***
> **step 3: 문서 기반 Q&A**
***
<img width="778" height="815" alt="스크린샷 2026-04-18 181037" src="https://github.com/user-attachments/assets/a3ea2dc9-5cb7-4411-88e1-ae8e29b7beaf" />

<img width="778" height="747" alt="스크린샷 2026-04-18 181045" src="https://github.com/user-attachments/assets/70336844-b412-4d6b-98e4-4a7c6de416e4" />


***
**실습 3: 코딩 보조 심화 - 코드생성**
***

***
> **복잡한 프로그램 성성 요청**
***
* Python으로 할 일 관리 프로그램(To-Do List)을 만들어줘
* 기능 요구사항 
1. 할 일추가/ 2. 할 일 목록보기/ 3. 할 일완료표시/ 4. 할 일 삭제/ 5. 파일에 저장하고 불러
오기(JSON)
* 코드 조건
• 함수로모듈화, 예외처리포함/ 상세한주석, 사용자친화적인메뉴인터페이스/ 초보자도이해
할수있는수준

***
"""
========================================
  파이썬 할 일 관리 프로그램 (To-Do List)
========================================
기능:
  1. 할 일 추가
  2. 할 일 목록 보기
  3. 할 일 완료 표시
  4. 할 일 삭제
  5. 파일 저장 및 불러오기 (JSON)
"""

import json      # JSON 파일 읽기/쓰기에 사용
import os        # 파일 존재 여부 확인에 사용
from datetime import datetime  # 날짜/시간 기록에 사용


# ── 저장 파일 경로 ──────────────────────────────────────────────────────────────
FILE_PATH = "todo_data.json"


# ══════════════════════════════════════════════════════════════════════════════
# [1] 파일 관련 함수
# ══════════════════════════════════════════════════════════════════════════════

def load_tasks():
    """
    JSON 파일에서 할 일 목록을 불러옵니다.
    파일이 없거나 손상된 경우 빈 리스트를 반환합니다.

    반환값:
        list: 할 일 딕셔너리들의 리스트
              예) [{"id": 1, "title": "공부하기", "done": False, "created_at": "2025-01-01 10:00"}]
    """
    # 파일이 존재하는지 먼저 확인
    if not os.path.exists(FILE_PATH):
        return []  # 파일 없으면 빈 리스트 반환

    try:
        # 파일을 읽기 모드로 열기 (UTF-8 인코딩으로 한글 지원)
        with open(FILE_PATH, "r", encoding="utf-8") as f:
            tasks = json.load(f)  # JSON → 파이썬 리스트로 변환
        return tasks

    except json.JSONDecodeError:
        # 파일 내용이 올바른 JSON 형식이 아닐 때
        print("⚠️  저장 파일이 손상되었습니다. 새로 시작합니다.")
        return []

    except Exception as e:
        # 그 외 예상치 못한 오류 처리
        print(f"⚠️  파일 불러오기 오류: {e}")
        return []


def save_tasks(tasks):
    """
    할 일 목록을 JSON 파일에 저장합니다.

    매개변수:
        tasks (list): 저장할 할 일 딕셔너리 리스트
    """
    try:
        # 파일을 쓰기 모드로 열기
        with open(FILE_PATH, "w", encoding="utf-8") as f:
            # indent=2 : 들여쓰기 2칸으로 보기 좋게 저장
            # ensure_ascii=False : 한글이 깨지지 않도록 설정
            json.dump(tasks, f, indent=2, ensure_ascii=False)

    except PermissionError:
        # 파일 쓰기 권한이 없을 때
        print("⚠️  파일 저장 권한이 없습니다.")

    except Exception as e:
        print(f"⚠️  파일 저장 오류: {e}")


# ══════════════════════════════════════════════════════════════════════════════
# [2] 할 일 관리 함수
# ══════════════════════════════════════════════════════════════════════════════

def generate_id(tasks):
    """
    새 할 일의 고유 ID를 생성합니다.
    기존 ID 중 가장 큰 값 + 1을 반환합니다.

    매개변수:
        tasks (list): 현재 할 일 리스트

    반환값:
        int: 새로운 고유 ID
    """
    if not tasks:
        return 1  # 목록이 비어있으면 1번부터 시작
    # 기존 ID 중 최댓값을 찾아 1을 더함
    return max(task["id"] for task in tasks) + 1


def add_task(tasks):
    """
    새로운 할 일을 목록에 추가합니다.

    매개변수:
        tasks (list): 현재 할 일 리스트 (이 함수 안에서 직접 수정됨)
    """
    print("\n── 할 일 추가 ──────────────────────────")

    # 할 일 내용 입력받기
    title = input("  추가할 할 일을 입력하세요: ").strip()
    # .strip() : 앞뒤 공백 제거

    # 빈 문자열 입력 방지
    if not title:
        print("  ❌ 할 일 내용을 입력해주세요.")
        return

    # 새 할 일 딕셔너리 생성
    new_task = {
        "id": generate_id(tasks),           # 고유 ID
        "title": title,                      # 할 일 내용
        "done": False,                       # 완료 여부 (처음엔 미완료)
        "created_at": datetime.now().strftime("%Y-%m-%d %H:%M")  # 생성 시각
    }

    tasks.append(new_task)   # 리스트에 추가
    save_tasks(tasks)        # 파일에 저장

    print(f"  ✅ '{title}' 이(가) 추가되었습니다! (ID: {new_task['id']})")


def view_tasks(tasks):
    """
    전체 할 일 목록을 출력합니다.

    매개변수:
        tasks (list): 출력할 할 일 리스트
    """
    print("\n── 할 일 목록 ──────────────────────────")

    if not tasks:
        print("  📭 등록된 할 일이 없습니다.")
        return

    # 완료/미완료 건수 계산
    total = len(tasks)
    done_count = sum(1 for task in tasks if task["done"])
    pending_count = total - done_count

    print(f"  전체: {total}개  |  완료: {done_count}개  |  미완료: {pending_count}개")
    print("  " + "─" * 45)

    # 각 할 일 출력
    for task in tasks:
        # 완료 여부에 따라 아이콘 변경
        status = "✅" if task["done"] else "⬜"
        # 완료된 항목은 제목에 취소선 느낌으로 표시
        title_display = f"[완료] {task['title']}" if task["done"] else task["title"]

        print(f"  {status} [{task['id']:>3}] {title_display}")
        print(f"        📅 등록일: {task['created_at']}")

    print("  " + "─" * 45)


def complete_task(tasks):
    """
    특정 할 일을 완료 상태로 변경합니다.

    매개변수:
        tasks (list): 현재 할 일 리스트
    """
    print("\n── 할 일 완료 표시 ─────────────────────")

    if not tasks:
        print("  📭 완료 처리할 할 일이 없습니다.")
        return

    # 현재 목록 먼저 보여주기
    view_tasks(tasks)

    try:
        # ID 입력받기 (숫자만 허용)
        task_id = int(input("  완료 처리할 할 일의 ID를 입력하세요: "))

    except ValueError:
        # 숫자가 아닌 값을 입력했을 때
        print("  ❌ 숫자로 입력해주세요.")
        return

    # 입력한 ID와 일치하는 할 일 찾기
    for task in tasks:
        if task["id"] == task_id:
            if task["done"]:
                # 이미 완료된 항목
                print(f"  ℹ️  '{task['title']}' 은(는) 이미 완료된 항목입니다.")
            else:
                task["done"] = True  # 완료 상태로 변경
                save_tasks(tasks)    # 파일 저장
                print(f"  ✅ '{task['title']}' 을(를) 완료 처리했습니다!")
            return

    # ID에 해당하는 항목이 없을 때
    print(f"  ❌ ID {task_id}에 해당하는 할 일을 찾을 수 없습니다.")


def delete_task(tasks):
    """
    특정 할 일을 목록에서 삭제합니다.

    매개변수:
        tasks (list): 현재 할 일 리스트 (이 함수 안에서 직접 수정됨)
    """
    print("\n── 할 일 삭제 ──────────────────────────")

    if not tasks:
        print("  📭 삭제할 할 일이 없습니다.")
        return

    # 현재 목록 먼저 보여주기
    view_tasks(tasks)

    try:
        task_id = int(input("  삭제할 할 일의 ID를 입력하세요: "))

    except ValueError:
        print("  ❌ 숫자로 입력해주세요.")
        return

    # 해당 ID의 할 일 찾기
    for task in tasks:
        if task["id"] == task_id:
            # 삭제 전 한 번 더 확인
            confirm = input(f"  정말로 '{task['title']}' 을(를) 삭제하시겠습니까? (y/n): ")

            if confirm.lower() == "y":
                tasks.remove(task)   # 리스트에서 제거
                save_tasks(tasks)    # 파일 저장
                print(f"  🗑️  '{task['title']}' 이(가) 삭제되었습니다.")
            else:
                print("  ↩️  삭제를 취소했습니다.")
            return

    print(f"  ❌ ID {task_id}에 해당하는 할 일을 찾을 수 없습니다.")


# ══════════════════════════════════════════════════════════════════════════════
# [3] 메뉴 및 메인 함수
# ══════════════════════════════════════════════════════════════════════════════

def print_menu():
    """메인 메뉴를 출력합니다."""
    print("\n" + "═" * 40)
    print("       📝  할 일 관리 프로그램")
    print("═" * 40)
    print("  1️⃣   할 일 추가")
    print("  2️⃣   할 일 목록 보기")
    print("  3️⃣   할 일 완료 표시")
    print("  4️⃣   할 일 삭제")
    print("  0️⃣   종료")
    print("═" * 40)


def main():
    """
    프로그램의 진입점(Entry Point)입니다.
    메뉴를 반복해서 보여주고, 사용자 입력에 따라 적절한 함수를 호출합니다.
    """
    print("\n  🎉 할 일 관리 프로그램을 시작합니다!")

    # 프로그램 시작 시 기존 데이터 불러오기
    tasks = load_tasks()

    if tasks:
        print(f"  📂 저장된 할 일 {len(tasks)}개를 불러왔습니다.")

    # ── 메인 루프 ─────────────────────────────────────────────────────────────
    while True:
        print_menu()

        try:
            choice = input("  메뉴를 선택하세요 (0~4): ").strip()

        except KeyboardInterrupt:
            # Ctrl+C 로 강제 종료 시 처리
            print("\n\n  👋 프로그램을 종료합니다. 안녕히 가세요!")
            break

        # 입력값에 따라 해당 기능 실행
        if choice == "1":
            add_task(tasks)

        elif choice == "2":
            view_tasks(tasks)

        elif choice == "3":
            complete_task(tasks)

        elif choice == "4":
            delete_task(tasks)

        elif choice == "0":
            print("\n  👋 프로그램을 종료합니다. 안녕히 가세요!")
            break

        else:
            # 0~4 외의 입력 처리
            print("  ❌ 잘못된 입력입니다. 0~4 사이의 숫자를 입력해주세요.")


# ── 프로그램 시작점 ────────────────────────────────────────────────────────────
# 이 파일을 직접 실행할 때만 main()이 호출됩니다.
# 다른 파일에서 import 할 때는 호출되지 않습니다.
if __name__ == "__main__":
    main()
***
**실습 3: 코딩 보조 심화 - 리팩토링**
***


> **코드 리팩토링 요청**
*  위에서만든코드를객체지향프로그래밍(OOP) 방식으로리팩토링해줘.
*  요청: 클래스 구조설계, 각 메서드의역할설명, 왜OOP가더좋은지설명

"""
================================================================
  파이썬 할 일 관리 프로그램 (OOP 리팩토링 버전)
================================================================

■ 클래스 설계 구조
  ┌─────────────┐       ┌──────────────────┐       ┌─────────────────┐
  │    Task     │  ───▶ │   TaskManager    │  ───▶ │   TodoApp       │
  │  (할 일 1개) │       │  (할 일 목록 관리) │       │  (UI/메뉴 담당)  │
  └─────────────┘       └──────────────────┘       └─────────────────┘
  데이터 표현            비즈니스 로직               사용자 인터페이스

■ OOP 핵심 개념 적용
  - 캡슐화(Encapsulation) : 데이터와 기능을 클래스 안에 묶음
  - 단일 책임 원칙(SRP)   : 각 클래스는 하나의 역할만 담당
  - 정보 은닉             : 내부 구현을 숨기고 메서드로만 접근
"""

import json
import os
from datetime import datetime


# ══════════════════════════════════════════════════════════════════════════════
# 클래스 1: Task  ─  "할 일 하나"를 표현하는 클래스
# ══════════════════════════════════════════════════════════════════════════════
class Task:
    """
    할 일 한 개를 나타내는 클래스입니다.

    ▶ 역할: 데이터 표현 (Data Model)
      - 이전 코드에서는 딕셔너리 {"id":1, "title":"공부", "done":False} 로
        데이터를 다뤘습니다.
      - OOP에서는 Task 객체로 만들어, 데이터와 관련 기능을 함께 묶습니다.

    ▶ 속성 (Attributes)
      - task_id   : 고유 번호 (int)
      - title     : 할 일 내용 (str)
      - done      : 완료 여부 (bool)
      - created_at: 생성 시각 (str)
    """

    def __init__(self, task_id: int, title: str,
                 done: bool = False, created_at: str = None):
        """
        Task 객체를 초기화합니다. (생성자)

        매개변수:
            task_id    : 고유 ID
            title      : 할 일 내용
            done       : 완료 여부 (기본값: False)
            created_at : 생성 시각 (기본값: 현재 시각 자동 기록)
        """
        self.task_id    = task_id
        self.title      = title
        self.done       = done
        # created_at 이 None 이면 현재 시각을 자동으로 기록
        self.created_at = created_at or datetime.now().strftime("%Y-%m-%d %H:%M")

    # ── 완료 처리 ─────────────────────────────────────────────────────────────
    def mark_done(self):
        """
        이 할 일을 완료 상태로 변경합니다.

        ▶ 이전 코드: task["done"] = True  (딕셔너리를 직접 수정)
        ▶ OOP 방식 : task.mark_done()     (메서드를 통해 변경 → 의미 명확)
        """
        self.done = True

    # ── 딕셔너리 변환 (JSON 저장용) ──────────────────────────────────────────
    def to_dict(self) -> dict:
        """
        Task 객체를 딕셔너리로 변환합니다. (JSON 파일 저장에 사용)

        반환값:
            dict: {"id": ..., "title": ..., "done": ..., "created_at": ...}
        """
        return {
            "id"        : self.task_id,
            "title"     : self.title,
            "done"      : self.done,
            "created_at": self.created_at
        }

    # ── 딕셔너리 → Task 객체 변환 (JSON 불러오기용) ───────────────────────────
    @classmethod
    def from_dict(cls, data: dict) -> "Task":
        """
        딕셔너리를 Task 객체로 변환합니다. (JSON 파일 불러오기에 사용)

        @classmethod : 객체 없이 클래스 이름으로 바로 호출 가능
                       예) task = Task.from_dict({"id": 1, ...})

        매개변수:
            data: JSON에서 읽어온 딕셔너리

        반환값:
            Task: 새로운 Task 객체
        """
        return cls(
            task_id    = data["id"],
            title      = data["title"],
            done       = data["done"],
            created_at = data["created_at"]
        )

    # ── 출력 표현 ─────────────────────────────────────────────────────────────
    def __str__(self) -> str:
        """
        print(task) 했을 때 보여줄 문자열을 정의합니다.

        파이썬 특수 메서드(Magic Method) 중 하나로,
        객체를 문자열로 표현하는 방법을 직접 지정할 수 있습니다.
        """
        status       = "✅" if self.done else "⬜"
        title_display = f"[완료] {self.title}" if self.done else self.title
        return (
            f"  {status} [{self.task_id:>3}] {title_display}\n"
            f"        📅 등록일: {self.created_at}"
        )


# ══════════════════════════════════════════════════════════════════════════════
# 클래스 2: TaskManager  ─  할 일 목록 전체를 관리하는 클래스
# ══════════════════════════════════════════════════════════════════════════════
class TaskManager:
    """
    할 일 목록의 추가·조회·완료·삭제와 파일 저장/불러오기를 담당합니다.

    ▶ 역할: 비즈니스 로직 (Business Logic)
      - 이전 코드에서는 tasks 리스트를 함수마다 인자로 넘겨야 했습니다.
      - OOP에서는 self._tasks 로 클래스 내부에 데이터를 보관하므로
        어떤 메서드에서도 별도 인자 없이 데이터에 접근할 수 있습니다.

    ▶ 캡슐화 예시
      - self._tasks : 언더스코어(_)로 시작 → "외부에서 직접 건드리지 마세요"
                      라는 파이썬 관례 (완전히 막지는 않지만 의도를 전달)
    """

    FILE_PATH = "todo_data.json"  # 클래스 변수: 모든 인스턴스가 공유

    def __init__(self):
        """
        TaskManager 초기화.
        프로그램 시작 시 JSON 파일에서 기존 데이터를 자동으로 불러옵니다.
        """
        # _tasks : 내부에서 관리하는 Task 객체 리스트
        self._tasks: list[Task] = []
        self._load()  # 초기화 즉시 파일에서 불러오기

    # ── 내부 헬퍼 메서드 (파일 I/O) ──────────────────────────────────────────

    def _load(self):
        """
        JSON 파일에서 할 일 목록을 읽어 self._tasks 에 저장합니다.
        (언더스코어 시작 → 외부에서 직접 호출하지 않는 내부 메서드)
        """
        if not os.path.exists(self.FILE_PATH):
            return  # 파일 없으면 그냥 빈 리스트로 시작

        try:
            with open(self.FILE_PATH, "r", encoding="utf-8") as f:
                raw_list = json.load(f)  # 딕셔너리 리스트

            # 딕셔너리 → Task 객체로 변환하여 저장
            self._tasks = [Task.from_dict(d) for d in raw_list]

        except json.JSONDecodeError:
            print("⚠️  저장 파일이 손상되었습니다. 새로 시작합니다.")
            self._tasks = []

        except Exception as e:
            print(f"⚠️  파일 불러오기 오류: {e}")
            self._tasks = []

    def _save(self):
        """
        현재 self._tasks 를 JSON 파일에 저장합니다.
        데이터가 변경될 때마다 내부적으로 자동 호출됩니다.
        """
        try:
            with open(self.FILE_PATH, "w", encoding="utf-8") as f:
                # Task 객체 → 딕셔너리로 변환 후 저장
                json.dump(
                    [task.to_dict() for task in self._tasks],
                    f, indent=2, ensure_ascii=False
                )
        except PermissionError:
            print("⚠️  파일 저장 권한이 없습니다.")
        except Exception as e:
            print(f"⚠️  파일 저장 오류: {e}")

    def _generate_id(self) -> int:
        """
        새 할 일의 고유 ID를 생성합니다.
        기존 ID 중 최댓값 + 1을 반환합니다.
        """
        if not self._tasks:
            return 1
        return max(task.task_id for task in self._tasks) + 1

    def _find_task(self, task_id: int) -> Task | None:
        """
        ID로 Task 객체를 찾아 반환합니다.
        없으면 None 을 반환합니다.

        ▶ 이전 코드: for 루프를 add/complete/delete 함수마다 반복 작성
        ▶ OOP 방식 : 공통 로직을 _find_task() 하나로 묶어 재사용
                    → 코드 중복 제거 (DRY 원칙: Don't Repeat Yourself)
        """
        for task in self._tasks:
            if task.task_id == task_id:
                return task
        return None

    # ── 공개 메서드 (Public Interface) ───────────────────────────────────────
    # 아래 메서드들은 외부(TodoApp)에서 호출하는 공개 인터페이스입니다.

    @property
    def count(self) -> int:
        """전체 할 일 개수를 반환합니다. (읽기 전용 속성)"""
        return len(self._tasks)

    @property
    def tasks(self) -> list[Task]:
        """
        할 일 목록의 복사본을 반환합니다.

        @property : 메서드를 속성처럼 쓸 수 있게 합니다.
                    manager.tasks() 대신 manager.tasks 로 접근

        복사본을 반환하는 이유:
            원본 리스트를 직접 노출하면 외부에서 _tasks 를 마음대로
            수정할 수 있습니다. 복사본을 주면 읽기만 가능합니다.
            → 캡슐화(정보 은닉) 실천
        """
        return list(self._tasks)

    def add(self, title: str) -> Task:
        """
        새 할 일을 추가합니다.

        매개변수:
            title: 할 일 내용 문자열

        반환값:
            Task: 새로 생성된 Task 객체

        발생 예외:
            ValueError: title 이 빈 문자열일 때
        """
        if not title:
            raise ValueError("할 일 내용을 입력해주세요.")

        new_task = Task(task_id=self._generate_id(), title=title)
        self._tasks.append(new_task)
        self._save()       # 변경 즉시 파일 저장
        return new_task

    def complete(self, task_id: int) -> Task:
        """
        ID에 해당하는 할 일을 완료 처리합니다.

        반환값:
            Task: 완료 처리된 Task 객체

        발생 예외:
            KeyError   : ID에 해당하는 할 일이 없을 때
            RuntimeError: 이미 완료된 항목일 때
        """
        task = self._find_task(task_id)
        if task is None:
            raise KeyError(f"ID {task_id}에 해당하는 할 일이 없습니다.")
        if task.done:
            raise RuntimeError(f"'{task.title}'은(는) 이미 완료된 항목입니다.")

        task.mark_done()
        self._save()
        return task

    def delete(self, task_id: int) -> Task:
        """
        ID에 해당하는 할 일을 삭제합니다.

        반환값:
            Task: 삭제된 Task 객체

        발생 예외:
            KeyError: ID에 해당하는 할 일이 없을 때
        """
        task = self._find_task(task_id)
        if task is None:
            raise KeyError(f"ID {task_id}에 해당하는 할 일이 없습니다.")

        self._tasks.remove(task)
        self._save()
        return task

    def get_stats(self) -> dict:
        """
        할 일 통계 정보를 딕셔너리로 반환합니다.

        반환값:
            dict: {"total": 전체수, "done": 완료수, "pending": 미완료수}

        ▶ 이전 코드: view_tasks() 함수 안에 통계 계산 코드가 섞여 있었습니다.
        ▶ OOP 방식 : 통계 계산을 별도 메서드로 분리 → 재사용 가능
        """
        total   = len(self._tasks)
        done    = sum(1 for t in self._tasks if t.done)
        return {"total": total, "done": done, "pending": total - done}


# ══════════════════════════════════════════════════════════════════════════════
# 클래스 3: TodoApp  ─  메뉴와 사용자 입출력을 담당하는 클래스
# ══════════════════════════════════════════════════════════════════════════════
class TodoApp:
    """
    사용자와의 상호작용(메뉴, 입력, 출력)을 전담하는 클래스입니다.

    ▶ 역할: 사용자 인터페이스 (UI Layer)
      - TaskManager 는 '무엇을 할지'만 알고, 화면 출력은 모릅니다.
      - TodoApp 은 화면 출력과 입력만 담당하고, 데이터 처리는 모릅니다.
      - 이렇게 역할을 나누면, 나중에 GUI(tkinter)나 웹(Flask)으로 바꿀 때
        TodoApp 만 새로 만들고 TaskManager 는 그대로 재사용할 수 있습니다!

    ▶ 구성
      - self.manager : TaskManager 객체 (데이터 처리 위임)
      - self._menu_actions : 메뉴 번호 → 메서드 매핑 딕셔너리
    """

    def __init__(self):
        """TodoApp 초기화: TaskManager 생성 및 메뉴 액션 등록"""
        self.manager = TaskManager()

        # 메뉴 번호와 실행할 메서드를 딕셔너리로 연결
        # 이전 코드: if/elif 체인으로 각 번호를 일일이 비교
        # OOP 방식 : 딕셔너리 조회(O(1))로 바로 해당 메서드 호출
        self._menu_actions = {
            "1": self._handle_add,
            "2": self._handle_view,
            "3": self._handle_complete,
            "4": self._handle_delete,
        }

    # ── 메뉴 출력 ─────────────────────────────────────────────────────────────
    def _print_menu(self):
        """메인 메뉴를 출력합니다."""
        stats = self.manager.get_stats()
        print("\n" + "═" * 42)
        print("        📝  할 일 관리 프로그램")
        print(f"   전체: {stats['total']}개 | 완료: {stats['done']}개 | 미완료: {stats['pending']}개")
        print("═" * 42)
        print("  1️⃣   할 일 추가")
        print("  2️⃣   할 일 목록 보기")
        print("  3️⃣   할 일 완료 표시")
        print("  4️⃣   할 일 삭제")
        print("  0️⃣   종료")
        print("═" * 42)

    # ── 각 기능 핸들러 (Handle = 처리) ───────────────────────────────────────

    def _handle_add(self):
        """
        [1] 할 일 추가 화면을 처리합니다.

        ▶ 역할 분리 확인:
          - 입력/출력     → 이 메서드(TodoApp)가 담당
          - 실제 추가 처리 → self.manager.add() 가 담당
        """
        print("\n── 할 일 추가 ──────────────────────────")
        title = input("  추가할 할 일을 입력하세요: ").strip()

        try:
            new_task = self.manager.add(title)
            print(f"  ✅ '{new_task.title}' 이(가) 추가되었습니다! (ID: {new_task.task_id})")
        except ValueError as e:
            # TaskManager.add()가 raise 한 예외를 여기서 잡아 출력
            print(f"  ❌ {e}")

    def _handle_view(self):
        """[2] 전체 할 일 목록 화면을 출력합니다."""
        print("\n── 할 일 목록 ──────────────────────────")
        tasks = self.manager.tasks  # 복사본 받아오기

        if not tasks:
            print("  📭 등록된 할 일이 없습니다.")
            return

        stats = self.manager.get_stats()
        print(f"  전체: {stats['total']}개  |  완료: {stats['done']}개  |  미완료: {stats['pending']}개")
        print("  " + "─" * 45)

        for task in tasks:
            print(task)      # Task.__str__() 자동 호출

        print("  " + "─" * 45)

    def _handle_complete(self):
        """[3] 할 일 완료 처리 화면을 처리합니다."""
        print("\n── 할 일 완료 표시 ─────────────────────")

        if self.manager.count == 0:
            print("  📭 완료 처리할 할 일이 없습니다.")
            return

        self._handle_view()

        try:
            task_id = int(input("  완료 처리할 할 일의 ID를 입력하세요: "))
            task    = self.manager.complete(task_id)
            print(f"  ✅ '{task.title}' 을(를) 완료 처리했습니다!")

        except ValueError:
            print("  ❌ 숫자로 입력해주세요.")
        except (KeyError, RuntimeError) as e:
            # KeyError: ID 없음 / RuntimeError: 이미 완료
            print(f"  ℹ️  {e}")

    def _handle_delete(self):
        """[4] 할 일 삭제 화면을 처리합니다."""
        print("\n── 할 일 삭제 ──────────────────────────")

        if self.manager.count == 0:
            print("  📭 삭제할 할 일이 없습니다.")
            return

        self._handle_view()

        try:
            task_id = int(input("  삭제할 할 일의 ID를 입력하세요: "))
            # 삭제 전 대상 이름 확인을 위해 먼저 찾기
            target  = self.manager._find_task(task_id)
            if target is None:
                print(f"  ❌ ID {task_id}에 해당하는 할 일을 찾을 수 없습니다.")
                return

            confirm = input(f"  정말로 '{target.title}' 을(를) 삭제하시겠습니까? (y/n): ")
            if confirm.lower() == "y":
                deleted = self.manager.delete(task_id)
                print(f"  🗑️  '{deleted.title}' 이(가) 삭제되었습니다.")
            else:
                print("  ↩️  삭제를 취소했습니다.")

        except ValueError:
            print("  ❌ 숫자로 입력해주세요.")
        except KeyError as e:
            print(f"  ❌ {e}")

    # ── 메인 루프 ─────────────────────────────────────────────────────────────
    def run(self):
        """
        프로그램 메인 루프를 실행합니다.
        메뉴를 반복 출력하고, 사용자 선택에 따라 핸들러를 호출합니다.

        ▶ 이전 코드와 비교:
          if choice == "1": add_task(tasks)
          elif choice == "2": view_tasks(tasks)
          ...

        ▶ OOP 방식:
          action = self._menu_actions.get(choice)
          action()
          → 새 메뉴를 추가할 때 딕셔너리에 한 줄만 추가하면 됩니다!
        """
        print("\n  🎉 할 일 관리 프로그램을 시작합니다!")

        if self.manager.count > 0:
            print(f"  📂 저장된 할 일 {self.manager.count}개를 불러왔습니다.")

        while True:
            self._print_menu()

            try:
                choice = input("  메뉴를 선택하세요 (0~4): ").strip()
            except KeyboardInterrupt:
                print("\n\n  👋 프로그램을 종료합니다. 안녕히 가세요!")
                break

            if choice == "0":
                print("\n  👋 프로그램을 종료합니다. 안녕히 가세요!")
                break

            # 딕셔너리에서 해당 메서드를 꺼내 바로 호출
            action = self._menu_actions.get(choice)
            if action:
                action()
            else:
                print("  ❌ 잘못된 입력입니다. 0~4 사이의 숫자를 입력해주세요.")


# ══════════════════════════════════════════════════════════════════════════════
# 프로그램 시작점
# ══════════════════════════════════════════════════════════════════════════════
if __name__ == "__main__":
    app = TodoApp()   # 앱 객체 생성
    app.run()         # 실행



***
> **코드 분석 요청**
***
위에 만들었던 코드를 분석해 달라고 요청

<img width="860" height="988" alt="스크린샷 2026-04-18 183238" src="https://github.com/user-attachments/assets/22ec8b47-5f58-4a36-a81f-8b2ecad4058e" />


***
실습 4: ChatGPT vs Claude 비교 체험
***

> **같은 질문으로 비교**


***
> **질문 1 - 논리적 분석: 인공지능이 인간의 일자리를 대체한다는 주장에 대해 찬성과 반대 의견을 각각 3가지씩 논리적으로 정리해줘**
***

** Claude**

<img width="745" height="921" alt="스크린샷 2026-04-18 183626" src="https://github.com/user-attachments/assets/262f53b3-2ddc-42a2-b0a0-b489385d7dae" />

***

**ChatGPT**

<img width="758" height="991" alt="스크린샷 2026-04-18 183655" src="https://github.com/user-attachments/assets/17c7f0e9-55f8-49f7-bdb4-41882cd075ca" />

***
> **질문 2 - 창의적 글쓰기: ai가 감정을 가지게 된 미래 세계를 배경으로 100자 내외의 짧은 이야기를 써줘**
***


** Claude**

<img width="758" height="424" alt="스크린샷 2026-04-18 184056" src="https://github.com/user-attachments/assets/69a834d5-0734-467d-8af7-4cd6bb505d36" />

***



**ChatGPT**

<img width="763" height="232" alt="스크린샷 2026-04-18 184114" src="https://github.com/user-attachments/assets/70d7dd4d-6716-43e5-9bc3-d318b2b977eb" />

***
**비교 분석**
***

*** 논리적분석-어느AI가더체계적인가?**


*** 창의적글쓰기-어느AI가더재미있는가?**
대사까지 넣어가며 감정이입을 하게 해주었던 Claude가 조금더 재미있었던것 같다

*** 응답스타일-톤, 구조, 표현 방식의차이**
Claude는 ChatGPT 보다 좀 여러 아이콘을 사용하며 가독성이 좋았다

*** 개인선호도-1-5점으로평가**
오늘 글쓰기만 놓고 보았을때는  Claude 4점,ChatGPT3점으로 평가하고싶다



***
