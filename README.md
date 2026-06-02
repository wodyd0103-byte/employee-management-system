# 직원 관리 시스템 (Employee Management System) 

자바 **객체지향 + 디자인 패턴**을 적용해 만든 콘솔 기반 직원 관리 애플리케이션입니다.
자바 심화 과정의 종합 프로젝트로, 확장 가능하고 테스트 가능한 구조를 목표로 했습니다.

## 🧩 주요 설계

- **인터페이스 기반 설계** — `EmployeeService`, `EmployeeDao`, `Printable`, `Contract`
- **DAO 패턴** — `EmployeeDaoImpl` / `EmployeeDaoMock` 으로 데이터 접근 추상화
- **상속 구조** — `Employee` → `FullTime`(정규직), `Intern`(인턴)
- **전략(Strategy) 패턴** — `StrategyDemo`
- **팩토리(Factory) 패턴** — `EmployeeFactory`
- **파일 입출력** — `EmployeeFileReader` / `EmployeeFileWriter`
- **예외 처리 & 안전 입력** — `SafeInput`, `ExceptionTest`
- **단위 테스트** — `EmployeeServiceTest`, `EmployeeManagerTest`, `FinalProjectTest`

## 🛠️ 사용 기술
- Java (콘솔 애플리케이션)
- 객체지향 4대 특성 (캡슐화·상속·다형성·추상화)
- DAO / Strategy / Factory 디자인 패턴

## ▶️ 실행
```bash
javac *.java
java MainApp
```

총 26개 클래스로 구성되어 있습니다.
