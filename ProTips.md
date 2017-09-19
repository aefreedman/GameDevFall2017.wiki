# Quality of Life Shortcuts

* You have static access to the `Main Camera` `component` in any script by referencing `UnityEngine.Camera.main`.
    * You can access any other component via the component reference, for example: `UnityEngine.Camera.main.gameObject.transform.position = new Vector3(0, 0, 0);`