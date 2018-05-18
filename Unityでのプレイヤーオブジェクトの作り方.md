- モデルデータを、一番上に設定しない！
- Create Emptyで空のゲームオブジェクトを作って、モデルはその子供にするとよい
- Rigidbodyを、一番親のオブジェクトに追加
- 以下のプログラムを入力

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour {

    Rigidbody rb;

    // Use this for initialization
    void Start () {
        rb = GetComponent<Rigidbody>();
        //rb.velocity = new Vector3(-1f, 0, 0);
    }
	
    // Update is called once per frame
    void Update () {
        Vector3 move = new Vector3(0f, 0, 0);
        rb.velocity = move;

        // Debug.Log(Input.GetAxisRaw("Horizontal"));
        // Debug.Log(Input.GetAxisRaw("Vertical"));
    }
}
```

- 動いたら、Asset Storeからキャラクターをダウンロードして、Playerの子供にして、CapsuleのMesh Rendererを無効にすると、キャラを差し替える

