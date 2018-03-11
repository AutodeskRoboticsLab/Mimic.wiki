This module contains basic configuration parameters for Mimic.

Most of the parameters defined here are global, but may require modification such as for specific installation preferences or different installed robots.

---

<details><summary>INSTALLED_ROBOTS</summary>
<p>  

Contains a list of supported robots in a ```[robot_name], [file_path]``` pair and must correspond with a valid Maya .ma file that has been rigged appropriately. ```[file_path]``` should point to the [mimic/rigs](https://github.com/AutodeskRoboticsLab/Mimic/wiki/Rigs) directory.

</details>

<details><summary>REQUIRED_PLUGINS</summary>
<p>  

Contains a list of required plugins that must be loaded into Maya's Plug-in manager for MIMIC to work properly

</details>
