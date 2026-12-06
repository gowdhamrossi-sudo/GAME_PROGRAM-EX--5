# GAME_PROGRAM-EX--5
## Making Player to collect the ammo and increase the bullet spawn count.

##  Aim
To implement a gameplay feature where the player collects ammo pickups in the game world. Upon collecting ammo, the player's ammo count increases, enabling more bullet spawns (shots).

---

## Procedure

### 1. Setup Player Character

- Open your `PlayerCharacter` Blueprint.s
- Add a new **Integer** variable named `AmmoCount`.
- Set an initial default value (e.g., `AmmoCount = 10`).
- Ensure you have a shooting mechanism in place that uses `AmmoCount` to determine if a bullet can be fired.

### 2. Create Ammo Pickup Blueprint

- Go to the Content Browser → Right-click → **Blueprint Class** → Select **Actor** → Name it `BP_AmmoPickup`.
- Add components:
  - **Static Mesh**: Representing the ammo (e.g., a bullet or crate).
  - **Sphere Collision**: To detect overlap with the player.
- In the Event Graph of `BP_AmmoPickup`:
  - Use `OnComponentBeginOverlap` on the Sphere Collision.
  - Cast to `PlayerCharacter`.
  - Increase the player’s `AmmoCount` (e.g., `AmmoCount += 5`).
  - Optionally, play a pickup sound or effect.
  - Destroy the ammo pickup actor.

### 3. Update Shooting Logic (Optional)

- In your player’s shooting logic:
  - Before spawning a bullet, check `if AmmoCount > 0`.
  - If true:
    - Spawn bullet.
    - Decrease `AmmoCount` by 1.

### 4. Place Ammo in the World

- Drag instances of `BP_AmmoPickup` into your level from the Content Browser.
- Adjust position, mesh, and pickup range as needed.

---

## Output
<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/8a72bf07-b1f3-40c8-989e-525a5f5ad791" />
<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/dc8b354c-3b91-4a7f-8400-ab8f0147d925" />
<img width="1335" height="839" alt="image" src="https://github.com/user-attachments/assets/97f1f21a-118e-4e50-9643-1cbe170e72d4" />
<img width="1134" height="765" alt="image" src="https://github.com/user-attachments/assets/89d3d716-f4b8-4309-a488-5c9202130494" />


##  Result

- The player starts with a limited number of bullets.
- When the player overlaps with an ammo pickup:
  - The ammo is collected.
  - The player's `AmmoCount` increases.
- The player can now fire additional bullets based on the updated ammo count.
