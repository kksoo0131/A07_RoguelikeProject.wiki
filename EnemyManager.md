[< Readme](https://github.com/kksoo0131/A07_RoguelikeProject/tree/main#readme)

# EnemyManager

Enemy들을 생성하는 싱글톤 클래스 입니다.

Enum에 몬스터들의 Prefab의 이름을 등록해서 관리합니다.


# Code Summary

<details>

## Field

-  Dictionary<eMonsterName, GameObject> Prefabs
   - 몬스터들의 프리펩을 Enum eMonsterName 을 Key로 저장합니다.

## Method

- LoadEnemyPrefabs()
  - Resources/Prefabs/Enemy 아래에 있는 GameObject드을 전부 가져와서 Dictionary에 넣습니다.

- SpawnMonster()
  - 몬스터를 선택해서 Instantiate합니다. 
  - 몬스터의 조합, 마릿 수, 스폰위치를 지정할 수 있도록 오버로딩을 사용했습니다.

</details>

# Code

<details>

```cs
using System;
using System.Collections.Generic;
using UnityEngine;

public enum eMonsterName
{
    // 몬스터 프리펩의 이름을 등록
    GreenSlime,
    BlueSlime,
    RedSlime,
    Golem,
}

public class EnemyManager 
{
    private static EnemyManager _instance;

    public static EnemyManager Instance
    {
        get
        {
            if(_instance == null )
                _instance = new EnemyManager();
            return _instance;
        }
    }

    public EnemyManager()
    {
        Prefabs = new Dictionary<eMonsterName, GameObject>();
        LoadEnemyPrefabs();
    }

    public Dictionary<eMonsterName, GameObject> Prefabs { get; private set; }

    private void LoadEnemyPrefabs()
    {
        var gameObjects = Resources.LoadAll<GameObject>("Prefabs/Enemy");

        foreach (GameObject go in gameObjects)
        {
            object key;
            if (Enum.TryParse(typeof(eMonsterName), go.name, out key))
            {
                Prefabs.Add((eMonsterName)key, go);
            }
            else
            {
                Debug.Log("eMonsterName에 없는 몬스터 입니다.");
            }
            
        }
    }

    // 지정한 몬스터 한마리를 지정 위치에 소환
    public void SpawnMonster(eMonsterName type, Vector2 spawnPoint)
    {
        GameObject prefab = Prefabs[type];
        GameObject.Instantiate(prefab, spawnPoint, Quaternion.identity);
    }
   
    public void SpawnMonster(eMonsterName type, Vector2 spawnPoint, int spawnNum)
    {
        for(int i =0; i < spawnNum; i++)
        {
            GameObject prefab = Prefabs[type];
            GameObject.Instantiate(prefab, spawnPoint, Quaternion.identity);
        }
    }
    

    // 지정된 몬스터 집합의 몬스터를 spawnPoint에 소환한다
    public void SpawnMonster(eMonsterName[] typeArray, Vector2[] spawnPoints)
    {
        eMonsterName key = (eMonsterName)UnityEngine.Random.Range(0, typeArray.Length);
        int index = UnityEngine.Random.Range(0, spawnPoints.Length);
        Vector2 spawnPoint = spawnPoints[index];
        GameObject prefab = Prefabs[key];
        GameObject.Instantiate(prefab, spawnPoint, Quaternion.identity);
    }

    public void SpawnMonster(eMonsterName[] typeArray, Vector2[] spawnPoints, int spawnNum)
    {
        for(int i =0; i< spawnNum; i++)
        {
            eMonsterName key = (eMonsterName)UnityEngine.Random.Range(0, typeArray.Length);
            int index = UnityEngine.Random.Range(0, spawnPoints.Length);
            Vector2 spawnPoint = spawnPoints[index];
            GameObject prefab = Prefabs[key];
            GameObject.Instantiate(prefab, spawnPoint, Quaternion.identity);
        }
    }

}

```

</details>