### 1

Класс TaskEntity представляет собой задачу. У него есть наследники, которые представляют разные типы задач. 
Например, SetLimitTaskEntity, PauseTaskEntity, ResumeTaskEntity и т.д.

По каждой задаче проводится голосование.
Когда набирается достаточно голосов 'за' или 'против', задача выполняется или отклоняется. 
У родительского класса TaskEntity есть метод applyDecision. Каждый потомок сам его реализует.
Но метод createTaskDecision (который вызывается через API), работает с ними одинаково. 


```java
public TaskResponse createTaskDecision(TaskEntity task, DecisionType decision) {
    //...

    TaskEntity applied = task.applyDecision(decision);
    TaskEntity savedTask = taskRepository.save(applied);
    return taskMapper.toResponse(savedTask, decision);
}
```

Мне кажется, это пример того, когда наследование полезно. Все подтипы TaskEntity - это почти равноправные объекты с небольшими отличиями.
И мы объявляем функции, которые принимают родительский тип, и передаем туда дочерние типы. 

Также, для этой иерархии тесты сделаны как набор тестов суперкласса, который должен автоматически запускаться и успешно проходить для дочерних классов.

```java
@Test
void applyDecision_SetLimitTask() {
    TaskEntity task = SetLimitTaskEntity.builder()
            .limit(new BigDecimal("5000"))
            .build();
    applyDecisionToTask(task);
}

@Test
void applyDecision_PauseTask() {
    PauseTaskEntity task = PauseTaskEntity.builder()
            .pause(true)
            .build();
    applyDecisionToTask(task);
}

@Test
void applyDecisionToTask(TaskEntity task) {

    task.setApproveThreshold(1);
    TaskEntity approvedTask = task.applyDecision(DecisionType.APPROVE);

    assertEquals(TaskStatus.IN_EXECUTION, approvedTask.getNewStatus());
    assertTrue(approvedTask.shouldStartOperation());
}
```

### 2

В доменной модели есть иерархия классов, которые представляют собой смарт-контракты различных типов. 
Они наследуются от абстрактного класса AbstractSmartContract. 

Сервис вычитывает блоки из блокчейна, парсит их, и в случае если найден интересующий нас смарт-контракт, преобразует в объект нашей доменной модели, к потомку AbstractSmartContract конкретного типа. 

Для каждого подтипа есть класс-обертка, которые тоже образуют иерархию, и наследуются от абстрактного класса AbstractSmartContractWrapper. При создании подтипа AbstractSmartContractWrapper выполняется валидация объекта blockchain.SmartContract smartContract, и каждый конкретный подтип содержит логику преобразования SmartContract в нужный подтип AbstractSmartContract, который получаем при вызове метода map.


```java
//метод принимает blockchain.SmartContract - класс из API, который предоставляет блокчейн
 public AbstractSmartContract map(blockchain.SmartContract smartContract)  {

     //...
     AbstractSmartContractWrapper wrapper = getWrapper(smartContract); // возвращает нужный подтип класса-обертки
     return map(wrapper);
}

public AbstractSmartContract map(AbstractSmartContractWrapper wrapper)  {
    //...
    return wrapper.getDomainSmartContract(); // возвращает объект нашей доменной модели
}

```
Здесь иерархия равноправных объектов, потомков AbstractSmartContract. 

### 3 

Пример, где наследование возможно излишне. 

Есть иерархия классов, которые отвечают за обработку входящего сообщения (Inbox), все наследуются от AbstractInboxProcessor.
Каждый подтип обрабатывет свой InboxType. 
По сути, вся иерархия нужна только чтобы переопределить метод process родительского класса.

```java

public class InboxService {
    Map<InboxType, AbstractInboxProcessor> processors;

    public void process(Inbox inbox) {
        Optional.ofNullable(processors.get(inbox.getInboxType()))
                .orElseThrow(() -> new IllegalStateException(...)
                .process(inbox); //вызываем переопределенный метод
        //...
    }
}
```

Также, в иерархии есть класс InboxProcessorWithCorrelation. От него наследуются несколько процессоров, который проверяют, что во входящем сообщении есть correlationId. 
Они переиспользуют protected метод, который объявлен в классе InboxProcessorWithCorrelation.
Тут возможно стоило как раз сделать интерфейс WithCorrelation, а метод вынести в отдельный класс, который инжектируется в эти процессоры.
Сделать композицию вместо наследования.
