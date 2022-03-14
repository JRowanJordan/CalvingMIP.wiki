****Model overview****

f.ETISh (fast Elementary Thermomechanical Ice Sheet model) is an ice sheet model applicable to major ice sheets on Earth (both land-terminating and marine ice sheets) as well as on other planets (such as the Martian North Pole Layered Deposits). It reduces the three dimensional nature of ice sheet flow and its dynamics to a two-dimensional problem, while keeping the essential (or elementary) characteristics of ice sheet and ice stream flow. Processes controlling grounding line motion are adapted in such a way that they can be represented at coarser resolutions. This way, the model can more easily be integrated within computational-demanding Earth-system models. For the purpose of this integration, the PICO [Potsdam Ice-shelf Cavity mOdel; [Reese et al., 2018](https://tc.copernicus.org/articles/12/1969/2018/)] has been implemented in v1.1 that links far-field ocean temperature and salinity to sub-shelf melting via a box model of overturning circulation within ice-shelf cavities [(Olbers and Hellmer, 2010)](https://link.springer.com/article/10.1007/s10236-009-0252-z) and is further extended with the plume parametrization [(Lazeroms et al., 2018)](https://tc.copernicus.org/articles/12/49/2018/) due to [(Pelle et al., 2019)](https://tc.copernicus.org/articles/13/1043/2019/) in v1.4. Furthermore, calving, hydrofracturing, and basal hydrology coupled to basal sliding have been implemented in v1.3. Sea-level fingerprinting as well as a porous water model in subglacial till has been implemented in v1.5. Changes in v1.6 concern the introduction of ‘ArcOcean’, to control growth and demise of ice shelves as a function of their angle to open ocean [[Pollard and DeConto 2012](https://gmd.copernicus.org/articles/5/1273/2012/gmd-5-1273-2012.html), [Pollard et al., 2015](https://www.sciencedirect.com/science/article/pii/S0012821X14007961)] An initial description of the f.ETISh model (v1.0) is given in [Pattyn et al., 2017](https://www.cambridge.org/core/journals/journal-of-glaciology/article/groundingline-migration-in-planview-marine-icesheet-models-results-of-the-ice2sea-mismip3d-intercomparison/907970F6B3715340FECE9DF4ECF2E98A). e model consists of diagnostic equations for ice velocities, and three prognostic equations for the temporal evolution of ice thickness, ice temperature, and bedrock deformation beneath the ice. Prescribed boundary fields are equilibrium bedrock topography, basal sliding coefficients, geothermal heat flux, and sea level. Present-day mean surface air temperatures and precipitation are derived from data assimilation within climate models. Optionally, ablation is determined from a Positive Degree-Day model.

**Calving laws** 

Ice-front calving is obtained from the large scale stress field [Pollard et al., 2015](https://www.sciencedirect.com/science/article/pii/S0012821X14007961)], based on the horizontal divergence of the ice-shelf velocities and which is similar to parametrizations used elsewhere [[Martin et. al., 2011](https://tc.copernicus.org/articles/5/727/2011/), [Winkelman et. al., 2011](https://tc.copernicus.org/articles/5/715/2011/), [Levermann et al., 2012](https://tc.copernicus.org/articles/6/273/2012/)]. Extensional stress is obtained via strain rate and the model SSA rheology. No distinction is made here between along-flow and transverse strains, whose combined effect is represented by ice divergence.

* <img src="https://render.githubusercontent.com/render/math?math=d_{s}= \frac{2}{\rho_{i}g}(\frac{\dot{\epsilon}}{A})^{\frac{1}{n}}">

* <img src="https://render.githubusercontent.com/render/math?math=d_{b}= (\frac{\rho{i}}{\rho_{w}-\rho_{i}}) \frac{2}{\rho_{i}g}(\frac{\dot{\epsilon}}{A})^{\frac{1}{n}}">

where <img src="https://render.githubusercontent.com/render/math?math=d_{s}"> and <img src="https://render.githubusercontent.com/render/math?math=d_{b}"> are depths of dry-surface and basal crevasses respectively, and <img src="https://render.githubusercontent.com/render/math?math=\dot{\epsilon}"> is ice divergence. Calving is potentially applied to all points within the ice shelf, but the setting of divergence <img src="https://render.githubusercontent.com/render/math?math=\dot{\epsilon}"> depends on whether the floating ice covers all or a fraction of the cell area.
A sub-grid parametrization of fractional ice area is used to set an adjusted ice thickness _h_ and fractional cover <img src="https://render.githubusercontent.com/render/math?math=f_{i}">. At the ice-shelf edge adjacent to open ocean, the adjusted thickness _h_ is the average of adjacent interior shelf thicknesses, each multiplied by a “downstream thinning” factor 1−w[1−exp(∆x/100)], where the weight w = min[1, hu/(ha exp(−∆x/100)], where ∆x is the grid size in km, hu is the unadjusted (grid-mean) ice thickness of the edge point, and ha is the thickness of the adjacent interior point. The weight w is used to force
h ≈ ha for small amounts of ice (hu  ha), and to apply more downstream thinning when the edge cell has substantial ice cover. As in Pollard and DeConto [2012b], the fractional ice cover of the edge point is set to fi = hu/h, conserving ice mass.


For interior points (with fi = 1), ε˙ in (36–37) is set to the grid-scale divergence of ice velocity ∂u/∂x+∂v/∂y. For edge points (with fi < 1), it is set to the longitudinal spreading value for a freely floating unconfined ice face, using the adjusted ice thickness h as described above.

An additional calving rate due to accumulated strain (valid for large ice shelves), is
parametrized as

where h is ice thickness (adjusted as above if at the shelf edge) and u is local ice speed. da is zero for speeds up to 1600 m a−1
, and approaches h as speeds increase to ∼1900 m a−1 and above, as they do in the outer regions of the Ross and Ronne shelves. A pragmatic constraint is imposed for thin floating ice,


<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">


**Model implementation of calving**

**Model capability checks**