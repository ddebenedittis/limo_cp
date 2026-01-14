# Limo Centro Piaggio

## Robot Names

For multi-robot usage, the robot user names have been renamed according to their code (written on the rear side):
- lm2935 ([classic](https://github.com/agilexrobotics/limo_pro_doc/blob/master/Limo%20Pro%20Ros2%20Foxy%20user%20manual(EN).md)) (ROS 1 & ROS 2 foxy)
- lm2936 ([classic](https://github.com/agilexrobotics/limo_pro_doc/blob/master/Limo%20Pro%20Ros2%20Foxy%20user%20manual(EN).md)) (ROS 1 & ROS 2 foxy)
- lm2591 ([nuc](https://github.com/agilexrobotics/limo_ros2_doc/blob/master/LIMO-ROS2-humble(EN).md)) (ROS 2 humble)
- lm2613 ([nuc](https://github.com/agilexrobotics/limo_ros2_doc/blob/master/LIMO-ROS2-humble(EN).md)) (ROS 2 humble)
- lm3011 (armed one) (ROS 1 & ROS 2 foxy)

Their username is `agilex` and the password is `agx` for all robots.

To connect to a specific robot, connect both devices to the same network and use
```shell
ssh -X agilex@lmxxxx.local
```
and enter the password when prompted.

## Quick Setup

Install terminator and sshpass if not already installed:
```shell
sudo apt install terminator sshpass
```

Run
```shell
nano ~/.config/terminator/config
```
and paste the following configuration (or integrate it into your existing one):
<details>
<summary>Terminator Configuration</summary>

```ini
[global_config]
[keybindings]
[profiles]
  [[default]]
    background_color = "#300a24"
    foreground_color = "#ffffff"
    scrollback_lines = 5000
  [[ssh_lm2935]]
    background_color = "#300a24"
    foreground_color = "#ffffff"
    scrollback_lines = 5000
    use_custom_command = True
    custom_command = 'bash -lc "sshpass -p agx ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -X agilex@lm2935.local; exec bash"'
  [[ssh_lm2936]]
    background_color = "#300a24"
    foreground_color = "#ffffff"
    scrollback_lines = 5000
    use_custom_command = True
    custom_command = 'bash -lc "sshpass -p agx ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -X agilex@lm2936.local; exec bash"'
  [[ssh_lm2591]]
    background_color = "#300a24"
    foreground_color = "#ffffff"
    scrollback_lines = 5000
    use_custom_command = True
    custom_command = 'bash -lc "sshpass -p agx ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -X agilex@lm2591.local; exec bash"'
  [[ssh_lm2613]]
    background_color = "#300a24"
    foreground_color = "#ffffff"
    scrollback_lines = 5000
    use_custom_command = True
    custom_command = 'bash -lc "sshpass -p agx ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -X agilex@lm2613.local; exec bash"'
[layouts]
  [[default]]
    [[[window0]]]
      type = Window
      parent = ""
    [[[child1]]]
      type = Terminal
      parent = window0
  [[limo]]
    [[[window0]]]
      type = Window
      parent = ""
    
    [[[vsplit0]]]
      type = VPaned
      parent = window0
    
    [[[hsplit_top]]]
      type = HPaned
      parent = vsplit0
    
    [[[topleft]]]
      type = Terminal
      parent = hsplit_top
      profile = ssh_lm2935
    
    [[[topright]]]
      type = Terminal
      parent = hsplit_top
      profile = ssh_lm2936
    
    [[[hsplit_bot]]]
      type = HPaned
      parent = vsplit0
    
    [[[botleft]]]
      type = Terminal
      parent = hsplit_bot
      profile = ssh_lm2591
    
    [[[botright]]]
      type = Terminal
      parent = hsplit_bot
      profile = ssh_lm2613
[plugins]
```
</details>
Keep in mind to adjust the ROS_DOMAIN_ID if needed. Additionally, this does not give a fuck about security 😄.

## Qualisys

Qualisys topics create issues with Limos.
Run it on a different `ROS_DOMAIN_ID` and bridge only the `rigid_bodies` topic.

Install `ros-$ROS_DISTRO-domain-bridge` and, on your on computer, run
```shell
ros2 run domain_bridge domain_bridge src/bridge/example_bridge_config.yaml
```
after setting up the yaml (see [here](https://github.com/ros2/domain_bridge)).

## Limo

Launch the controller with
```shell
ros2 launch limo_base limo_base.launch.py [namespace:=<robot_name>]
```
with optional argument `namespace`.