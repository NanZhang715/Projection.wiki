ArcGIS 投影：（Project 地方独立坐标系）


建筑物CAD采用地方坐标系，需要投影为Geographic Coordination System,由于独立地方坐标系的Projected Coordination System的extent不在投影范围内，无法直接投影，所以必须move到正确位置进行投影。

1. Define 地方独立坐标系。
1. Move至正确位置（单位 米）。
1. Project至Geographic Coordination System。
1. 重新Move至原位置（单位 度）。  Degree = Meters／（2PI✖️地球半径）✖️360度 

