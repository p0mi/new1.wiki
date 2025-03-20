```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop HealthCheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```


```Graphviz

<details> 
<summary></summary>
custom_mark21	
@startuml
start
:init;
-> test of color;
if (color?) is (<color:red>red) then
:print red;
else 
:print not red;
note right: no color
endif
partition End {
:end;
}
-> this is the end;
end
@enduml
custom_mark21
</details>
```
```mermaid
erDiagram
    QUESTION ||--|{ CHOICE : has
    VIRTUALS ||--o{ AUDIT_LOG : logs
    VIRTUALS }|..|{ USER : owns
    AUDIT_LOG }|..|{ USER : performs
    CHOICE {
        uuid question_id
        char choice_text
        int votes
    }
    QUESTION {
        uuid id
        char question_text
        DateTime pub_date
    }
    VIRTUALS {
        uuid id
        char hostname
        char protocol
        int user_id
        char address
        int port
        char user_vm
        char password_vm
        bool ignore_cert
    }
    AUDIT_LOG {
        uuid id
        char action
        DateTime time
        int virtual_id
        int user_id
    }
    USER {
        uuid id
        chat username
        char password
    }
```

***
```mermaid
C4Context
    title Диаграмма C4 для системы мониторинга виртуальных машин

    Person(Пользователь, "Пользователь системы")

    System_Boundary(System, "Система мониторинга виртуальных машин") {
        Container(Frontend, "Frontend", "Технология: [Vite + ReactJs]")
        Container(Backend, "Backend", "Технология: [Django]")
        Container(Reporting, "Отчетность", "Технология: [Plotly Dash]")
        Container(Database, "Database", "MySQL")
        Container(Microservices, "Микросервисная система", "Сервис мониторинга виртуальных машин")
    }

    Rel(Пользователь, Frontend, "Использует")
    Rel(Frontend, Backend, "Взаимодействует")
    Rel(Backend, Reporting, "Генерирует отчеты")
    Rel(Backend, Database, "Чтение/запись данных")
    Rel(Backend, Microservices, "Взаимодействует")
```