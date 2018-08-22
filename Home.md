# Importing the Package
* Assets -> Import Package -> Custom Package
* After importing this package into Unity and waiting a few seconds for the scripts to compile.

# Using the Prefab Tile Assets
* Drag the TestAsset or the AnimationTestAsset into the Tile Palette
* Paint the tiles into the scene with the Default Brush



# Creating Prefab Tiles and Animated Prefab Tiles from the Menu
* Add a Prefab Tile or an Animated Prefab Tile to the project via the Assets menu.
  * Assets -> Create -> Prefab Tile     (or)
  * Assets -> Create -> Animated Prefab Tile

### Using the Prefab Tile
* Create a prefab
  * Drag a sprite into the Hierarchy panel
  * Add a Collider2D
  * In the Collider2D component, check Is Trigger
  * Add a Rigidbody2D
  * In the Rigidbody2D component, set Body Type to Static
  * Add a C# script component


```C#
using UnityEngine;

public class TerrainType : MonoBehaviour
{
    public string Type;

    private void OnTriggerEnter2D(Collider2D collision)
    {
        Debug.Log("You are walking on " + Type);
    }
}

```

    * Set the value for Type in the Inspector
    * Drag to the Project panel to create the prefab and delete from the Hierarchy panel

Set up the Prefab Tile
* Select the Prefab Tile
* In the Inspector, set Number of Animated to 1
* In the Associated Prefab field, drag in the prefab created above
* Select a sprite for Sprite 1 that will represent the Tile in the Tile Palette window
* Drag the Prefab Tile into the Tile Palette Window
