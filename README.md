# Photon and electron meet matter

An interactive simulator. Fire photons or electrons at almost any material and watch what happens.

**Open it:** https://yasseralizadeh.github.io/photon-electron-simulator/

- **Photon:** one wavelength slider from radio waves to gamma rays.
- **Electron:** beam energy from 10 eV to 100 MeV.
- **Phenomena list:** tap one of 24, from Rayleigh scattering to pair production, and everything sets itself up.
- **Sample:** choose the material, thickness, angle and surface finish.

Everything is in `index.html`. There is nothing to install or build.

## Accuracy

This is a learning tool with approximate physics. Don't use it for design work. The page shows how reliable the numbers are at the current setting.

On this page, type a chemical formula or one of about 500 built-in material names. Small spelling mistakes are fine. Looking up any other name with AI works only in the [Claude version](https://claude.ai/artifact/2FSgvdZVChsfHqRZVN2YuQ).

## Data sources

- [refractiveindex.info](https://refractiveindex.info/): measured optical data for silicon ([Green 2008](https://doi.org/10.1016/j.solmat.2008.06.009)), copper, silver and gold ([Johnson and Christy 1972](https://doi.org/10.1103/PhysRevB.6.4370)), aluminum ([Rakić 1995](https://doi.org/10.1364/AO.34.004755)) water ([Hale and Querry 1973](https://doi.org/10.1364/AO.12.000555)), ethanol and isopropyl alcohol ([Sani and Dell'Oro 2016](https://doi.org/10.1016/j.optmat.2016.06.041)), ethylene glycol ([Sani and Dell'Oro 2014](https://doi.org/10.1016/j.optmat.2014.04.035)) and infrared data for methanol ([Myers and others](https://doi.org/10.1177/0003702817742848)).
- [CXRO / Henke tables](https://henke.lbl.gov/optical_constants/): EUV and X-rays, 45 eV to 30 keV. Henke, Gullikson and Davis, Atomic Data and Nuclear Data Tables 54, 181 (1993).
- [NIST table for lead](https://physics.nist.gov/PhysRefData/XrayMassCoef/ElemTab/z82.html): used to check and tune gamma rays.
- [Joy and Luo 1989](https://doi.org/10.1002/sca.4950110404): electron energy loss below 10 keV.
- Other materials use typical or estimated optical values.

© 2026 Affectionate Alien · [affectionatealien.ai](https://affectionatealien.ai/)
