2D Rotation using input 'Speed' to determine the direction and speed.

`transform.Rotate(new Vector3(1, 0, 0) * Time.deltaTime * speed, Space.World);`

To make the world 3D, the ship will need 3D rotation, to I changed the rotation code to the following where the input is changed to three values (x, Y, Z).

`transform.Rotate(new Vector3(x, y, z) * Time.deltaTime, Space.World);`

