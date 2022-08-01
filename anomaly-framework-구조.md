# 📌 anomaly-framework 구조

> Author: Minjong Kim ([[IDstorage](https://github.com/IDstorage)](https://github.com/IDstorage))<br>Latest Update: 2022.08.01

---

<br><br><br>

### 0.  Basis

---

- namespace는 다음의 경우만 사용 가능하다.
  - Anomaly
  - Anomaly.Utils
  - Anomaly.Editor
  - **위 namespace를 사용하는 클래스는 모두 기반 시스템에 해당한다. 이외 파생 클래스는 담지 아니한다.**
- 자료구조, 디자인패턴등은 Anomaly.Utils에, 나머지는 Anomaly에 추가한다.
- Anomaly.Editor의 경우 partial class가 아닌 custom editor만 추가한다.

<br><br><br>

### 1.  CustomBehaviour와 UpdateManager

---

> MonoBehaviour의 성능 개선을 위해 제작한 base class

<br>

Unity에서 스크립트를 생성할 때 기본적으로 상속 받는 MonoBehaviour는 매직 함수가 많을 수록 성능 면에서 많은 부하가 있다. 매직 함수를 중앙에서 관리하는 UpdateManager에서 이를 모두 처리하고 Update류 매직 함수들의 사용을 최대한 절제하는 것을 목표로 한다.

<br><br>

```c#
public class Actor : CustomBehaviour
{
    private void Start() { ... }
    private void OnUpdate() { ... }
}
```

Update메서드의 이름이 변하는 것을 제외하면 MonoBehaviour와 동일하다.

<br><br>

사용을 위해 다음과 같은 특징을 알아둘 필요가 있다.

- MonoBehaviour를 완벽히 대체할 수 있다. (애시당초 MonoBehaviour를 상속받는다.)
- MonoBehaviour의 Start, Update등과 같이 만들 수 있는 매직 함수들은 다음과 같다.
  - OnFixedUpdate, OnUpdate, OnLateUpdate (== FixedUpdate, Update, LateUpdate)
- 이외의 함수들(Start, OnTriggerXXX, OnCollisionXXX, OnDestroy 등)은 그대로 사용할 수 있다.
- **CustomBehaviour.Initialize는 매직 함수와 컴포넌트 데이터를 모두 조회하여 등록하기 때문에 느리다.**
  - **필요에 의해 ```protected override void Initialize() { }```와 같이 해당 메서드를 오버라이드하여 최적화할 수 있다.**
  - **다만 이 경우 매직 함수나 컴포넌트 사용에 제약이 있을 수 있다. 사용처는 AnimationEventListener.cs를 참고하자.**

<br><br><br>

### 2.  CustomComponent

---

> Unity의 기본 Component와는 다르다.

<br>

특정 데이터와 행동의 집합이다. Unity의 컴포넌트와 차이점은 Inspector상에서 추가하는 것이 아니라 CustomBehaviour 필드로 추가하는 방식으로 사용한다.

```c#
public class Actor : CustomBehaviour
{
	[SerializeField]
	private ThirdPersonComponent thirdPerson;
}
// ...
public class ThirdPersonComponent : CustomComponent { ... }
```

만일 CustomComponent가 FixedUpdate, Update, LateUpdate 메서드를 사용해야 한다면 다음 인터페이스를 상속한다.

```c#
public class ThirdPersonComponent : CustomComponent, IFixedUpdater, IUpdater, ILateUpdater
{
    // by interface
	public void FixedUpdate() { ... }
    public void Update() { ... }
    public void LateUpdate() { ... }
}
```

인터페이스를 세 가지로 분리한 이유는 **FixedUpdate만 쓰거나 Update와 둘만 쓰거나 아예 안 쓰거나** 하는 경우를 만족시키기 위해 조합형을 채택했다. (이는 CustomBehaviour.Initialize가 자동으로 인식하여 실행한다.)

<br><br><br>

### 3.  EventManager & BaseEvent

---

> 같은 GameObject끼리 상호작용할 수 있다.

EventManager 클래스는 내부에 다음과 같은 구조를 가지고 있다.

```c#
private Queue<(BaseEvent targetEvent, EventParam param)> eventQueue = new Queue<(BaseEvent, EventParam)>();

//...

while (eventQueue.Count > 0)
{
	var current = eventQueue.Dequeue();
	current.targetEvent.Invoke(current.param);
}

```

내부에 (BaseEvent, EventParam) 큐를 가지고 있으며 AddEvent(BaseEvent, EventParam) 메서드로 큐에 추가하는 방식이다.

```c#
public class EventParam
{
    public GameObject sender, receiver;

    public bool IsValid()
    {
        return !ReferenceEquals(sender, null) && !ReferenceEquals(receiver, null);
    }
}


public abstract class BaseEvent
{
    public abstract void Invoke(EventParam param);
}
```

EventParam과 BaseEvent 모두 상속받아 새로운 Event, Param을 만드는 것이 가능하다.

<br><br>

이렇게 쌓인 메시지는 다음 프레임 (운이 좋다면 해당 프레임) 에 한꺼번에 실행된다. BaseEvent를 상속받은 이벤트들이 오버라이딩한 `void Invoke(EventParam)`를 호출한다. 이 과정은 예외 처리를 위해 System.Exception을 상속받아 새로운 예외를 구현하는 것과 일맥상통하다.

```c#
public class HitEvent : BaseEvent
{
    public override void Invoke(EventParam param)
    {
        Debug.Log($"{param.sender.name} hit {param.receiver.name}");
    }
}

```

예시로 제작한 HitEvent이다. Invoke에서 EventParam속 sender와 reciever를 사용해 누가 누굴 때렸는지 콘솔에 고자질한다.

<br><br><br>

---

<br><br><br><br><br>

### Appendix. A.  Utils

---

SAnomaly.Utils에 속한 클래스들은 현재 제작된 목록을 기준으로 설명한다. 이는 계속 업데이트될 수 있으며 별개의 문서로 제작할 수 있다.

- **PoolObject**
  - Object Pooling에 사용하는 클래스
  - 상속받아 PoolManager에 등록하여 풀링할 수 있다.
- [**[SmartCoroutine](https://gist.github.com/IDstorage/cb71e720f6e5c00479f5255943f41208)**](https://gist.github.com/IDstorage/cb71e720f6e5c00479f5255943f41208)
- [**[Stream](https://gist.github.com/IDstorage/8c0688445fed8ea990ef46da6a653386)**](https://gist.github.com/IDstorage/8c0688445fed8ea990ef46da6a653386)
- **SerializableDictionary<_Typ>**
  - Dictionary<Key, Value>는 기본적으로 직렬화가 불가능하다.
  - 이를 개선하기 위해 Key를 string으로 고정한 자료구조를 제작했다.
  - 사용법은 Dictionary와 동일하다. 만일 직렬화가 필요한 데이터의 경우 이를 사용하도록 하자.
- **PolymorphValue<_Typ> where _Typ : struct** (edit...)
  - 기본 값에 대해 상황에 따라 변경 가능한 자료구조다.
  - 기본 값이 수정되지 않고 Dictionary와 조합하여 구현되어 있다. 한 인스턴스에 대해 기본 값을 수정하지 않으면서 여러 값을 내포하고 싶을 때 사용한다. (FlexibleValue와 대비된다.)
- **FlexibleValue** (edit...)
  - 기본 값에 대해 추가, 배수값을 정하여 계산된 결과를 제공하는 클래스이다.
  - 예를 들어 대미지 계산에 대해, 스탯 대미지 5배 효과와 최종 대미지 5 증가라고 한다면 (x * 5) + 5를 property로 제공한다.
- **CustomSingletonBehaviour<_Typ> : CustomObject (edit...)**
  - Singleton과 CustomBehaviour를 결합한 디자인패턴이다.
- **Math (expand)**
  - static class로, 수학과 관련된 유용한 함수들을 모아놓은 클래스다. 필요에 따라 누구나 수정 가능하며 되도록 많은 함수를 담아 중복을 지양하는 것이 목표이다.
- [**[AssetSpotlight](https://gist.github.com/IDstorage/6be051d3a5715f2c6fdf56b1d71efcad)**](https://gist.github.com/IDstorage/6be051d3a5715f2c6fdf56b1d71efcad)

<br><br><br>

### Appendix. B.  Preference & PreferenceData

---

PreferenceData에는 각종 게임 설정값이 들어간다. 프레임 제한, 수직동기화, 커서 유무 등을 결정할 수 있고 이를 ScriptableObject로 직렬화한다. Preference는 이 데이터를 가지고 실제로 설정을 적용하는 역할을 하며 이는 Environment 씬에서 확인할 수 있다.

<br>

Preference 스크립트가 탑재된 오브젝트 (Environment 씬에 있음.) 는 Manager들을 생성하고 초기화해주는 스크립트 또한 가지고 있다. 새롭게 Manager 클래스를 작성하였다면 꼭 이 스크립트에 해당 클래스를 추가하자.

<br>

<br>

<br>

### Appendix. C. Environment Scene

---

게임을 실행하기 위해서는 Environment 씬을 불러올 필요가 있다. 해당 씬은 Preference 오브젝트에 의해 자동으로 해제되니 실행전 Hierarchy에 올려두기만 하자.