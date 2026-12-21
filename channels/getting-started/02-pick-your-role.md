# Pick Your Role
Find these under **Device Configuration > Device**.

## Client_Mute (Start Here)
**Best for:** Your everyday node.  
**Purpose:** Transmits only its own messages; does **not** rebroadcast for others.  
**Use when:**  
- You're not sure what role to pick.
- Your node lives in a pocket, backpack, or drawer where it can't contribute effectively.
- You have multiple nodes and another is better positioned to relay traffic.

## Client
**Best for:** A node with a decent antenna and clear line of sight (rooftop, vehicle, etc.).  
**Purpose:** Relays others' messages when needed. A better-positioned node (like a mountain router) can cancel a client's rebroadcast to keep the mesh quieter.  
**Use when:**  
- Your rooftop or vehicle node.
- Any deployment that can contribute to the mesh effectively.

## Client_Base
**Best for:** A node that should always rebroadcast to/from your nodes (set as favorites on the `Client_Base`).  
**Purpose:** Acts like `Client` normally, but **always** rebroadcasts messages to or from favorited nodes.  
**Use when:**  
- You rely on this node to reach the mesh (such as a rooftop or vehicle node).
- You're comfortable managing favorites as you add nodes — otherwise use `Client`.

## Router and Router_Late
**Best for:** Infrastructure nodes where rebroadcasting every packet benefits the mesh.  
**Purpose:** Always rebroadcasts every message it hears. For mountaintops, tall towers, or high-profile sites.  
**Use when:**  
- The node has strong links across much of the mesh and saves hops across town.
- The area isn't already served by another nearby router.
- You've coordinated with the infrastructure team.

**When in doubt, mute it out.** If unsure, pick `Client_Mute` and ask the community for help.
