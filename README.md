# kratos-rover
The main auto stack for IRC 2027

yay

| Submodule | Runs on | What it is |
|---|---|---|
| `Auto_nav2/` | Orin | GLIM, waypoints, Nav2, bring-up |
| `Auto_Cams/` | Orin | Camera streaming (`kratos_cameras`), camera messages (`kratos_msgs`), `orin_system_control` |
| `Auto_Gui/` | Operator laptop | Kratos Command Center GUI (`kratos_gui`) and the Cloudini decoder (private repo) |

Clone with `git clone --recurse-submodules git@github.com:Project-Kratos-28/kratos-rover.git`.
