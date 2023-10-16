[< Readme](https://github.com/kksoo0131/A07_RoguelikeProject/tree/main#readme)

# EnemyBehaviourController 

몬스터 GameObject에 컴포넌트로 부착된 IBehaviour들을 List로 관리하고 하나를 선택해서 실행합니다.


# Code Summary

<details>

## Field

- List<IBehaviour> BehavioursLis
  - 몬스터 GameObject에 컴포넌트로 부착된 IBehaviour들을 List로 관리합니다

## Method

- IBehaviour CurrentBehaviour
  - 현재 실행중인 Behaviour을 참조합니다.

- BehaviourUpdate()
  - 리스트에 있는 Behaviour들을 순회하면서 상태에 따라 다른 메서드를 실행시킵니다.

</details>

# Code

<details>

```cs
using System.Collections.Generic;
using UnityEngine;
using static UnityEngine.InputSystem.OnScreen.OnScreenStick;

public class EnemyBehaviourController : MonoBehaviour
{
    public IBehaviour CurrentBehaviour { get; set; }
    
    [SerializeField] public List<IBehaviour> BehavioursList = new List<IBehaviour>();

    private void Start()
    {
        foreach (IBehaviour behaviour in GetComponents<IBehaviour>())
        {
            BehavioursList.Add(behaviour);
        }
    }
    private void Update()
    {
        BehaviourUpdate();
        CurrentBehaviour?.OnAction();
    }

    // Action
    private void BehaviourUpdate()
    {
        List<IBehaviour> temp = new List<IBehaviour>();

        while(BehavioursList.Count > 0) 
        {
            IBehaviour behaviour = BehavioursList[0];
            BehavioursList.RemoveAt(0);

            switch (behaviour.State)
            {
                case StrategyState.Rest:
                    behaviour.OnRest();
                    break;
                case StrategyState.Ready:
                    break;
                case StrategyState.Action:
                    break;
                case StrategyState.CoolTime:
                    behaviour.OnCoolTime();
                    break;
                default:
                    break;
            }

            temp.Add(behaviour);
        }
        BehavioursList = temp;
    }
}

```

</details>