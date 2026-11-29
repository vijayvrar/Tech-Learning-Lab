# Unity 2D Platformer -- VIT Faculty Development Workshop

Step-by-step record of the Unity 2D platformer rebuilt for the VIT
Chennai workshop.

## Project details

-   Unity: 6.3 LTS
-   Template: Universal 2D
-   Project: `VIT_Unity_Workshop_Revision`
-   Scene: `01_2D_Basics`

## 1. Create the project

1.  Create a new Universal 2D project in Unity Hub.
2.  Name it `VIT_Unity_Workshop_Revision`.
3.  Create `Assets/Scenes`.
4.  Save the scene as `01_2D_Basics`.

## 2. Unity Editor panels

-   **Hierarchy:** lists scene GameObjects.
-   **Scene:** workspace for arranging objects.
-   **Game:** camera output.
-   **Inspector:** properties and components of the selected object.
-   **Project:** scripts, scenes and other assets.

## 3. Create GameObjects

Using **GameObject → 2D Object → Sprites**, create: - `Player` --
Circle - `Coin` -- Circle - `Obstacle` -- Square - `Ground` -- Square -
`Platform_01`, `Platform_02`, `Platform_03` -- Square - `Background` --
Square

Set Background Sprite Renderer **Order in Layer** to `-10`.

## 4. Arrange the environment

Starting Transform values (adjust if your camera framing differs):

  Object        Position (X,Y,Z)   Scale (X,Y,Z)
  ------------- ------------------ ---------------
  Background    (0,0,0)            (20,12,1)
  Ground        (0,-4,0)           (18,1,1)
  Player        (-6,-2.5,0)        (1,1,1)
  Platform_01   (-3,-1,0)          (4,0.5,1)
  Platform_02   (2,1,0)            (4,0.5,1)
  Platform_03   (6,3,0)            (3,0.5,1)
  Obstacle      (4,-3.5,0)         (1,1,1)
  Coin          (-3,0,0)           (0.5,0.5,1)

Suggested colours: Player blue, Coin gold/orange, Obstacle red,
platforms/ground contrasting dark colour, Background contrasting colour.

## 5. Add colliders

Add `BoxCollider2D` to Ground, Platform_01, Platform_02, Platform_03 and
Obstacle.

## 6. Configure Player physics

Select Player and add `Rigidbody2D` and `CircleCollider2D`. Set
Rigidbody2D: - Body Type: Dynamic - Gravity Scale: 1 - Constraints →
Freeze Rotation Z: enabled

Test that Player falls and lands on a platform.

## 7. Create the Ground layer

1.  Open the Layer dropdown and choose **Add Layer**.
2.  Create a layer named `Ground`.
3.  Assign it to Ground and all three platforms.
4.  Assign Obstacle too if the Player should be able to stand/jump on
    it.

## 8. Create GroundCheck

1.  Right-click Player in Hierarchy → **Create Empty**.
2.  Name it `GroundCheck`.
3.  Set its **local position** to X `0`, Y `-0.5`, Z `0`.

**Important troubleshooting note:** In this rebuild GroundCheck was
accidentally at local X `6`, Y `-2.66`. Ground detection stayed False.
Setting its local position to `(0, -0.5, 0)` placed the detector beneath
Player and fixed jumping.

## 9. Configure input handling

The script uses the legacy Input Manager API (`Input.GetAxis`,
`Input.GetKeyDown`). If Unity reports an input handling exception: 1.
Stop Play mode. 2. Open **Edit → Project Settings → Player**. 3. Under
**Other Settings → Configuration**, set **Active Input Handling** to
`Both`. 4. Restart Unity if prompted.

## 10. Create `PlayerMovement.cs`

Create `Assets/Scripts/PlayerMovement.cs` and use:

``` csharp
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    public float jumpForce = 8f;

    public Transform groundCheck;
    public LayerMask groundLayer;

    private Rigidbody2D rb;
    private bool isGrounded;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float moveX = Input.GetAxis("Horizontal");

        transform.Translate(
            Vector2.right * moveX * moveSpeed * Time.deltaTime
        );

        isGrounded = Physics2D.OverlapCircle(
            groundCheck.position,
            0.2f,
            groundLayer
        );

        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            rb.linearVelocity = new Vector2(
                rb.linearVelocity.x,
                jumpForce
            );
        }
    }
}
```

Unity 6 supports `Rigidbody2D.linearVelocity`.

## 11. Attach and configure the script

Attach `PlayerMovement.cs` to Player. Set: - Move Speed: `5` - Jump
Force: `8` - Ground Check: drag the `GroundCheck` child Transform into
the field. - Ground Layer: select `Ground`.

## 12. Test controls

-   `A` / `D` or Left / Right Arrow: move.
-   `Space`: jump when GroundCheck detects a collider on the Ground
    layer.

### If jumping does not work

Check: 1. GroundCheck reference is assigned. 2. Ground Layer is set to
`Ground`, not `Nothing`. 3. Ground and platforms are assigned to the
`Ground` layer. 4. GroundCheck local position is `(0, -0.5, 0)`.

For temporary diagnosis, add this immediately after the `OverlapCircle`
call:

``` csharp
Debug.Log("Grounded: " + isGrounded);
```

When Player is standing on a surface in the Ground layer, the Console
should show `Grounded: True`. Remove the log after testing.

## 13. Completed checklist

-   [x] Unity 6.3 LTS Universal 2D project created.
-   [x] Scene saved as `01_2D_Basics`.
-   [x] Player, Coin, Obstacle, Ground, platforms and Background
    created.
-   [x] Environment arranged; Background sorting order set to `-10`.
-   [x] BoxCollider2D added to Ground, platforms and Obstacle.
-   [x] Player Rigidbody2D and CircleCollider2D configured.
-   [x] Ground layer created and assigned.
-   [x] GroundCheck created and correctly positioned.
-   [x] Active Input Handling set to Both.
-   [x] PlayerMovement script attached.
-   [x] Horizontal movement, ground detection and jumping tested
    successfully.

## 14. Next steps (not completed yet)

1.  Create Idle, Walk and Jump animation clips.
2.  Add Animator parameters and transitions.
3.  Create a reusable Coin Prefab.
4.  Configure Player tag and coin collection.
5.  Optionally add an on-screen score counter.
6.  Build for Unity Web, test locally and deploy.

## Suggested GitHub repository structure

``` text
Unity-Workshop/
└── Unity-2D/
    ├── Assets/
    │   ├── Scripts/
    │   │   └── PlayerMovement.cs
    │   ├── Scenes/
    │   │   └── 01_2D_Basics.unity
    │   ├── Animations/
    │   └── Prefabs/
    ├── Packages/
    ├── ProjectSettings/
    ├── Documentation/
    │   └── README.md
    └── .gitignore
```

For a complete Unity project repository, include `Assets`, `Packages`
and `ProjectSettings`. Do not commit generated folders such as
`Library`, `Temp`, `Obj`, `Logs` or local build output. Only include
third-party assets if their licences permit redistribution.
