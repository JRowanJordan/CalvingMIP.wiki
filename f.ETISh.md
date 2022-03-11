Model overview. (A brief overview of the numerical ice model)

f.ETISh (fast Elementary Thermomechanical Ice Sheet model) is an ice sheet model applicable to major ice sheets on Earth (both land-terminating and marine ice sheets) as well as on other planets (such as the Martian North Pole Layered Deposits). It reduces the three dimensional nature of ice sheet flow and its dynamics to a two-dimensional problem, while keeping the essential (or elementary) characteristics of ice sheet and ice stream flow. Processes controlling grounding line motion are adapted in such a way that they can be represented at coarser resolutions. This way, the model can more easily be integrated within computational-demanding Earth-system models. For the purpose of this integration, the PICO [Potsdam Ice-shelf Cavity mOdel; Reese et al., 2018a] has been implemented in v1.1 that links far-field ocean temperature and salinity to sub-shelf melting via a box model of overturning circulation within ice-shelf cavities [Olbers and Hellmer, 2010] and is further extended with the plume parametrization [Lazeroms et al., 2018] due to Pelle et al. [2019] in v1.4. Furthermore, calving, hydrofracturing, and basal hydrology coupled to basal sliding have been implemented in v1.3. Sea-level fingerprinting as well as a porous water model in subglacial till has been implemented in v1.5. Changes in v1.6 concern the introduction of ‘ArcOcean’, to control growth and demise of ice shelves as a function of their angle to open ocean [Pollard and DeConto, 2012a, Pollard et al., 2015] An initial description of the f.ETISh model (v1.0) is given in Pattyn [2017]. e model consists of diagnostic equations for ice velocities, and three prognostic equations for the temporal evolution of ice thickness, ice temperature, and bedrock deformation beneath the ice. Prescribed boundary fields are equilibrium bedrock topography, basal sliding coefficients, geothermal heat flux, and sea level. Present-day mean surface air temperatures and precipitation are derived from data assimilation within climate models. Optionally, ablation is determined from a Positive Degree-Day model.





Calving laws used (What ice the model needs to remove, determined via some physical process)

Model implementation of calving (How the model removes the amount of ice determined by the calving law being used)

Basic model capability checks.