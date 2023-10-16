[< Readme](https://github.com/kksoo0131/A07_RoguelikeProject/tree/main#readme)

# IBeviour

몬스터들의 각 행동에서 구현해야할 부분들을 인터페이스로 만들었습니다.


# Code Summary

<details>

## Field

- StrategyState State
   - Enum StrategyState 으로 현재 행동의 상태(Rest 대기, Ready 준비, Action 실행, CoolTime 쿨타임)를 저장합니다 

- StrategyType Type
  - Enum StrategyType 으로 현재 행동의 타입(Move 이동, Hurt 피해를 받음, Attack 공격, Skill 스킬, Dead 죽음)을 저장합니다.

## Method

- OnRest()
  - 현재 상태가 Rest일때 실행될 메소드 입니다.

- OnAction()
  - 현재 상태가 Action일때 실행될 메소드 입니다.

- OffAction()
  - 현재 상태가 Action에서 벗어날 때 실행될 메소드 입니다.

- OnCoolTime()
  - 현재 상태가 CoolTime 일 때 실행될 메소드 입니다.

</details>

# Code

<details>

```cs
using System;

public enum StrategyState
{
    Rest, // 대기 상태 ( 행동에 대한 조건을 체크) 
    Ready,// 조건을 만족한 상태 현재 오브젝트의 상태를 확인하고 실행할 수 있는지 확인.
    Action,// 대기열에 들어간 상태
    CoolTime, // 쿨타임

}
public enum StratgeyType
{
    Move,
    Hurt,
    Attack,
    Skill,
    Dead,
    EndPoint,
}
public interface IBehaviour
{
    StrategyState State { get; set; }
    StratgeyType Type { get;}
    void OnRest();
    void OnAction();
    void OffAction();
    void OnCoolTime();
}

```

</details>