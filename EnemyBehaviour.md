[< Readme](https://github.com/kksoo0131/A07_RoguelikeProject/tree/main#readme)

# EnemyBehaviour

몬스터에게 꼭 필요한 것들을 추상클래스로 정의했습니다.


# Code Summary

<details>

## Field

- GameObject Target
   - Enemy가 추적하고있는 타겟을 저장합니다.

- EnemyAnimationController animationController
  - Enemy의 Animation들을 제어 합니다.

- EnemyBehaviourController behaviourController
  - Enemy의 Behaviour들을 제어 합니다.

- CharacterStats stats
  - Enemy의 스탯 정보를 저장합니다

## Method

- Vector2 Direction
  - 현재 오브젝트에서 Target까지의 방향을 return 합니다.

- float Distance
  - 현재 오브젝트에서 Target까지의 거리를 return 합니다.

- StartAction()
  - 이전의 Behaviou를 종료하고 새로운 Behaviour를 시작합니다.

- EndAction()
  - Behaviour를 종료하고 실행중인 CurrentBehaviour를 비웁니다.

-  StratgeyType? CurrentBehaviourType()
  - 현재 실행중인 Behaviour 타입을 return 합니다

</details>

# Code

<details>

```cs
using System;
using UnityEngine;

[Serializable]
public abstract class EnemyBehaviour : MonoBehaviour
{
    protected GameObject Target; // ÀÓ½Ã
    protected EnemyAnimationController animationController;
    protected EnemyBehaviourController behaviourController;
    protected CharacterStats stats;

    public Vector2 Direction { get { return (Target.transform.position - transform.position).normalized; } }
    public float Distance { get { return Vector3.Distance(transform.position, Target.transform.position); } }

    protected virtual void Awake()
    {
        
        animationController = GetComponent<EnemyAnimationController>();
        behaviourController = GetComponent<EnemyBehaviourController>();
    }

    protected virtual void Start()
    {
        Target = GameManager.Instance.PlayerInActive;
        stats = GetComponent<CharacterStatsHandler>().CurrentStats;
    }

    public void StartAction(IBehaviour behaviour)
    {
        IBehaviour prevBehaviour = behaviourController.CurrentBehaviour;
        if (prevBehaviour != null) 
        {
            EndAction(prevBehaviour);
        }
        behaviour.State = StrategyState.Action;
        behaviourController.CurrentBehaviour = behaviour;
    }

    public void EndAction(IBehaviour behaviour)
    {
        behaviour.OffAction();
        behaviourController.CurrentBehaviour = null;
        behaviour.State = StrategyState.CoolTime;
        
    }

    protected StratgeyType? CurrentBehaviourType()
    {
        if (behaviourController.CurrentBehaviour != null)
        {
            return behaviourController.CurrentBehaviour.Type;
        }

        return null;

    }
}

```

</details>