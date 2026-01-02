![Image](https://github.com/user-attachments/assets/dc3eaa62-ec46-4984-814a-56759c28a816)

# Unity Object Pooling Module

Unity 프로젝트에서 GC 부담을 최소화하고  
확장성과 디버깅 편의성을 함께 고려한 경량 오브젝트 풀링 모듈이다.

Instantiate / Destroy 반복으로 인한 프레임 드랍을 방지하고  
오브젝트의 생명주기를 명확하게 분리하는 것을 목표로 설계되었다.

---

## Features

- Instantiate / Destroy 반복 제거로 GC 최소화
- 명확한 오브젝트 생명주기 관리
- Transform 자동 초기화 (Position / Rotation / Scale)
- 프리팹 단위 풀 관리
- Scene View 디버그 오버레이 제공 (Editor 전용)

---

## Why Object Pooling?

Unity에서 다음과 같은 패턴은
성능 저하의 주요 원인이 된다.

Instantiate는 오브젝트를 생성하는 과정에서
힙 메모리를 새로 할당한다.

Destroy는 오브젝트를 즉시 제거하지 않고
GC 대상에 포함시킨다.

이 과정이 반복되면
런타임 중 메모리 할당과 해제가 누적되고,
특정 프레임에서 GC가 실행되며
눈에 띄는 프레임 드랍으로 이어질 수 있다.

오브젝트 풀링은 오브젝트를 한 번만 생성하고
이후에는 파괴하지 않고 재사용하는 방식이다.

이를 통해 런타임 중 GC 발생을 억제하고
프레임 안정성을 유지할 수 있다.


```c#
// Problematic Pattern
Instantiate(prefab);
Destroy(gameObject);
```

## Architecture

이 모듈은 크게 세 가지 역할로 구성된다.

**PoolManager**는 풀의 전반적인 생명주기를 관리한다.
프리팹을 기준으로 ObjectPool을 생성하고 유지한다.

**ObjectPool**은 하나의 프리팹만 담당하며,
활성 상태와 비활성 상태의 오브젝트를
명확하게 분리하여 관리한다.

비활성 오브젝트는 Stack으로 관리되며,
가장 최근에 반환된 오브젝트를
우선적으로 재사용한다.

**PooledObject**는 풀링 대상 오브젝트의
공통 베이스 클래스이다.
오브젝트 생명주기를 명확히 나누기 위한
생명주기 훅을 제공한다.

## Architecture Overview

```text
PoolManager
 ├─ ObjectPool
 │   ├─ inactive (Stack)
 │   └─ active (HashSet)
 └─ PooledObject
```

## PooledObject

**풀링 대상 오브젝트는 반드시
PooledObject를 상속해야 한다.**

이 클래스는 오브젝트의
생성, 사용, 반환 타이밍을
명확히 구분하기 위한 구조를 제공한다.

Transform 초기화는 공통 책임으로 처리되며,
오브젝트 고유의 상태 초기화만
사용자 코드에서 구현하도록 설계되었다.

```c#
public abstract class PooledObject : MonoBehaviour
{
    public int PoolId { get; internal set; }

    public void ReturnToPool()
    {
        PoolManager.Return(this);
    }

    internal void Internal_OnCreate()
    {
        CacheInitialTransform();
    }

    internal void Internal_OnSpawn()
    {
        ResetTransform();
        OnSpawn();
    }

    internal void Internal_OnReturn()
    {
        OnReturn();
    }

    private Vector3 initialLocalPos;
    private Quaternion initialLocalRot;
    private Vector3 initialLocalScale;

    private void CacheInitialTransform()
    {
        initialLocalPos = transform.localPosition;
        initialLocalRot = transform.localRotation;
        initialLocalScale = transform.localScale;
    }

    protected void ResetTransform()
    {
        transform.localPosition = initialLocalPos;
        transform.localRotation = initialLocalRot;
        transform.localScale = initialLocalScale;
    }

    protected virtual void OnSpawn() { }
    protected virtual void OnReturn() { }
}
```

## ObjectPool

ObjectPool은 하나의 프리팹만 담당한다.

비활성 오브젝트는 Stack으로 관리되며
활성 오브젝트는 HashSet으로 관리된다.

Spawn 시에는 inactive 풀에서
오브젝트를 재사용하고,
없을 경우에만 새로 생성한다.

Return 시에는 오브젝트를 비활성화하고
다시 inactive 풀로 되돌린다.

```c#
public class ObjectPool
{
    private readonly Stack<PooledObject> inactive = new();
    private readonly HashSet<PooledObject> active = new();

    public string Name => prefab.name;
    public int ActiveCount => active.Count;

    private readonly PooledObject prefab;
    private readonly int poolId;
    private readonly Transform root;

    public ObjectPool(PooledObject prefab, int poolId)
    {
        this.prefab = prefab;
        this.poolId = poolId;

        root = new GameObject($"[Pool] {prefab.name}").transform;
        Object.DontDestroyOnLoad(root.gameObject);
    }

    public PooledObject Spawn()
    {
        var obj = inactive.Count > 0
            ? inactive.Pop()
            : CreateNew();

        obj.gameObject.SetActive(true);
        obj.Internal_OnSpawn();
        active.Add(obj);
        return obj;
    }

    public void Return(PooledObject obj)
    {
        obj.Internal_OnReturn();
        obj.gameObject.SetActive(false);
        obj.transform.SetParent(root);
        active.Remove(obj);
        inactive.Push(obj);
    }

    private PooledObject CreateNew()
    {
        var obj = Object.Instantiate(prefab, root);
        obj.PoolId = poolId;
        obj.Internal_OnCreate();
        return obj;
    }
}
```

## PoolManager

PoolManager는 전역 접근 지점이다.

프리팹의 InstanceID를 기준으로
ObjectPool을 생성하고 관리한다.

사용자는 PoolManager를 통해서만
Spawn과 Return을 호출한다.

이로 인해 오브젝트 생성과 반환 흐름이
완전히 모듈 내부로 캡슐화된다.

```c#
public static class PoolManager
{
    private static readonly Dictionary<int, ObjectPool> pools = new();

    public static T Spawn<T>(T prefab) where T : PooledObject
    {
        int id = prefab.GetInstanceID();

        if (!pools.TryGetValue(id, out var pool))
        {
            pool = new ObjectPool(prefab, id);
            pools.Add(id, pool);
        }

        return (T)pool.Spawn();
    }

    public static void Return(PooledObject obj)
    {
        if (obj == null)
            return;

        if (pools.TryGetValue(obj.PoolId, out var pool))
        {
            pool.Return(obj);
        }
        else
        {
            Object.Destroy(obj.gameObject);
        }
    }
}
```
## Editor Debug Overlay

Play Mode에서 Scene View 좌측 상단에
현재 활성 상태인 풀 오브젝트 정보가 표시된다.

활성 상태의 오브젝트만 표시되므로
실제 사용량을 직관적으로 확인할 수 있다.

Editor 전용 코드이며
빌드에는 포함되지 않는다.





