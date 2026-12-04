# Ex3---Hurdle-Game-2D

## AIM:
To develop a 2D game using C# program in unity .

## ALGORITHM:
STEP 1: Create a 2D project in unity.

STEP 2: Add player,hurdles,coins,track in the frame and add the valid collider2D component.

STEP 3: Click Assets->Create-># Script.

STEP 4: Create player.cs and coinmanger script and add c# code.

STEP 5: Click canvas->Gamemanager->add Score and value.

STEP 6: Drag the script to player and coin.

STEP 7:Run the scene and display the output.

## PROGRAM:

### PLAYERSCRIPT.CS
```
using System.Collections;
using System.Collections.Generic;
using System.Security.Cryptography;
using UnityEngine;
using UnityEngine.SocialPlatforms.Impl;

public class player : MonoBehaviour
{
    public float speed;
    public float jumpforce;
    private Rigidbody2D rb;
    public Score cc;
    // Start is called before the first frame update
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    // Update is called once per frame
    void Update()
    {
        float moveinp = Input.GetAxisRaw("Horizontal");
        transform.position += new Vector3(moveinp, 0, 0) * speed * Time.deltaTime;
        if (Input.GetKeyDown(KeyCode.Space) && Mathf.Abs(rb.linearVelocity.y) < 0.001f)
        {
            rb.AddForce(new Vector2(0, jumpforce), ForceMode2D.Impulse);
        }
    }
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Destroy"))
        {
            cc.coincount++;
            Destroy(other.gameObject);
        }
    }
}
```

### COINMANAGER.CS
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
public class Score : MonoBehaviour
{
    // Start is called before the first frame update
    public int coincount;
    public Text Value;
    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        Value.text = coincount.ToString();
    }
}
```

## OUTPUT:
<img width="820" height="767" alt="WhatsApp Image 2026-12-04 at 11 04 00 AM" src="https://github.com/user-attachments/assets/accaf021-1340-4a5e-bca4-a26e83e4ecf7" />

<img width="960" height="477" alt="WhatsApp Image 2026-12-04 at 11 35 58 AM" src="https://github.com/user-attachments/assets/53702405-ca6d-4589-9f62-ea2f0b3baf97" />



## RESULT:

Thus a 2D game using C# program in unity is developed successfully.
