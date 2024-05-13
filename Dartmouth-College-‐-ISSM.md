# Experiment 1

# Experiment 2

# Experiment 3

```matlab
md.calving=calvingcalvingmip();
md.calving.experiment = 3;  % c=v
md.frontalforcings.meltingrate = zeros(md.mesh.numberofvertices,1);
md.frontalforcings.ablationrate = zeros(md.mesh.numberofvertices,1);
md.levelset.spclevelset = NaN(md.mesh.numberofvertices,1);
pos = find(md.mesh.vertexonboundary);
md.levelset.spclevelset(pos) = md.mask.ice_levelset(pos);
md.levelset.stabilization = 5;
md.levelset.reinit_frequency = 50;
```
# Experiment 4
```matlab
md.calving=calvingcalvingmip();
md.calving.experiment = 4;  % c=v
md.frontalforcings.meltingrate = zeros(md.mesh.numberofvertices,1);

Wt = [0:md.timestepping.time_step:500];
Wv = -750*sin(2*pi*Wt/1000);
md.frontalforcings.ablationrate = zeros(md.mesh.numberofvertices,1);

md.levelset.spclevelset = NaN(md.mesh.numberofvertices+1,4);
pos = find(md.mesh.vertexonboundary);
md.levelset.spclevelset(pos, 1) = md.mask.ice_levelset(pos);
md.levelset.spclevelset(pos, 2) = md.mask.ice_levelset(pos);
% set the ice free region at the initial state to be no ice forever
pos1 = find(md.mask.ice_levelset>0);
md.levelset.spclevelset(pos1, 3) = sign(md.mask.ice_levelset(pos1));
md.levelset.spclevelset(pos1, 4) = sign(md.mask.ice_levelset(pos1));
md.levelset.spclevelset(end,1:4) = [0,500,500.1,1000];

md.levelset.stabilization = 5;
md.levelset.reinit_frequency = 50;
```