> Author: Minjong Kim ([IDstorage](https://github.com/IDstorage))<br>Latest Update: 2022.08.25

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

<br>

```c#
public class Actor : CustomBehaviour
{
    private void Start() { ... }
    private void OnUpdate() { ... }
}
```

Update메서드의 이름이 변하는 것을 제외하면 MonoBehaviour와 동일하다.

<br>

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

### 3. Scene & Popup & Overlay

---



<br><br><br>

### 4. AInput & Device

---

> 다양한 플랫폼 지원을 위해!
> Required: InputSystem 1.2.0 

UnityEngine.Input과 KeyCode를 사용하면 멀티 플랫폼 지원에 어려움을 겪게 된다. 이를 보완하기 위해 InputSystem이 나왔지만 구 Input 클래스를 완전 대체할 수도 없었다. 이에 자체적으로 멀티 플랫폼 지원을 위해 버튼 입력에 한하여 구 Input 클래스를 대체할 수 있는 클래스를 제작하였다.

```c#
using Anomaly.Utils;

Device.Connect(Device.Type.Keyboard | Device.Type.Mouse);
// Device.Release(Device.Type.Gamepad);

if (AInput.IsPressed(AKeyCode.A))  { ... }
if (AInput.IsHeld(AKeyCode.S))     { ... }
if (AInput.IsReleased(AKeyCode.D)) { ... }
```

```Device.Connect(Device.Type)```로 지원하는 입력 기기를 선택할 수 있다. 반대로 ```Device.Release(Device.Type)```으로 해제할 수 있다. 현재 지원 여부는 ```Device.IsSupported(Device.Type)```으로 확인할 수 있다.

이렇게 지원 기기를 선택했다면 AInput 클래스의 메서드(IsPressed, IsHeld, IsReleased)로 UnityEngine.Input 클래스의 GetKeyDown, GetKey, GetKeyUp을 대체할 수 있다.

<br><br><br>

### 5.  EventDispatcher & BaseEvent & EventStream

---

> CustomBehaviour끼리 상호작용할 수 있다.

피격, 아이템 획득, 알림 등 특정 개체가 타 개체에게 이벤트를 전달하고 싶을 때 사용한다.
필요한 이벤트는 BaseEvent 클래스를 상속받아 구현한다.

```c#
public class HitEvent : BaseEvent
{
    public Collider hitPart;
}
```

이렇게 만든 이벤트를 그냥 보내면 아무도 받을 수 없는데, **이벤트를 받을 수 있는 객체**는 EventStream을 필드로 가지고 있어야 한다. EventStream은 주기적으로 자신에게 온 이벤트를 수집하는 Stream(Appendix 참고)이며 어떤 이벤트를 받을지 제너릭으로 명시해야 한다.

```c#
public class HitEventStream : EventStream<HitEvent>
{
    public HitEventStream(MonoBehaviour mono) : base(mono)
    {
    }
}

public class Actor : CustomBehaviour
{
    private HitEventStream stream;

    protected override void Initialize()
    {
        base.Initialize();

        stream = new HitEventStream(this);
        stream.AddListener(OnHit);
    }
}
```

객체 생성 후 AddListener 메서드를 사용해서 리스너를 등록하면 이벤트를 받을 준비가 끝난다.

이벤트를 보내기 위해서는 EventDispatcher 싱글턴 클래스를 사용한다.

```c#
var hitEvent = new HitEvent()
{
    sender = a,
    receiver = b,
    hitPart = coll
};
EventDispatcher.Instance.Send(hitEvent);
```

EventDispatcher 내부 이벤트 큐에 이벤트가 등록되며 아까 만든 HitEventStream을 가진 객체들이 이벤트를 자동으로 가져간다.

<br><br><br>

---

<br><br><br><br><br>

### Appendix. A.  Utils

---

SAnomaly.Utils에 속한 클래스들은 현재 제작된 목록을 기준으로 설명한다. 이는 계속 업데이트될 수 있으며 별개의 문서로 제작할 수 있다.

- **PoolObject**
  - Object Pooling에 사용하는 클래스
  - 상속받아 PoolManager에 등록하여 풀링할 수 있다.
- **[SmartCoroutine](https://gist.github.com/IDstorage/cb71e720f6e5c00479f5255943f41208)**
- **[Stream](https://gist.github.com/IDstorage/8c0688445fed8ea990ef46da6a653386)**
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
- **[AssetSpotlight](https://gist.github.com/IDstorage/6be051d3a5715f2c6fdf56b1d71efcad)**

<br><br><br>

### Appendix. B.  Preference & PreferenceData (fix)

---

Preference 클래스 수정중

~~PreferenceData에는 각종 게임 설정값이 들어간다. 프레임 제한, 수직동기화, 커서 유무 등을 결정할 수 있고 이를 ScriptableObject로 직렬화한다. Preference는 이 데이터를 가지고 실제로 설정을 적용하는 역할을 하며 이는 Environment 씬에서 확인할 수 있다.~~

<br>

~~Preference 스크립트가 탑재된 오브젝트 (Environment 씬에 있음.) 는 Manager들을 생성하고 초기화해주는 스크립트 또한 가지고 있다. 새롭게 Manager 클래스를 작성하였다면 꼭 이 스크립트에 해당 클래스를 추가하자.~~
