# References and software attribution

## Core upstream software

**MOFBuilder.** Li, C., & Ahlquist, M. S. G. (2026). MOFBuilder: automated end-to-end modeling of MOF dynamics for high-throughput screening. *npj Computational Materials, 12*, 156. [DOI](https://doi.org/10.1038/s41524-026-02086-x).

**MOFChecker.** Jin, X., Jablonka, K. M., Moubarak, E., Li, Y., & Smit, B. (2025). MOFChecker: a package for validating and correcting metal–organic framework (MOF) structures. *Digital Discovery, 4*(6), 1560–1569. [DOI](https://doi.org/10.1039/d5dd00109a).

## Attribution by workflow stage

| Stage | Software or method | References |
| --- | --- | --- |
| Structure generation | MOFBuilder; RDKit | Li & Ahlquist (2026); Landrum (2010) |
| Initial validation | MOFChecker; pymatgen | Jin et al. (2025); Ong et al. (2013) |
| Geometry relaxation and energies | MACE; ASE; BFGS | Batatia et al. (2022, 2025); Larsen et al. (2017); Shanno (1970); ASE documentation |
| Linker preparation | RDKit; UFF fallback | Landrum (2010); Rappe et al. (1992) |
| Adsorption | RASPA3; force-field background | Ran et al. (2024); Rappe et al. (1992); Mayo et al. (1990); Frenkel & Smit (2002) |
| Experimental comparison | CO₂ adsorption literature | Liang & Kang (2026); other relevant adsorption studies in REFERENCES.md |
| Visualisation | VESTA (thesis visualisation) | Momma & Izumi (2011) |

## Complete bibliography supplied by the author

The following references are retained from the supplied thesis bibliography; formatting has been lightly cleaned, but bibliographic metadata and DOI targets have not been independently verified. Inclusion does not imply every source is a direct code dependency. The exact CO₂ force-field source (including any TraPPE citation), MMFF citation and the exact MACE checkpoint attribution remain to be confirmed.

1. Atomic Simulation Environment (ASE). (n.d.). *Structure optimization*. ASE documentation. [https://ase.gitlab.io/ase/ase/optimize.html](https://ase.gitlab.io/ase/ase/optimize.html)

2. Batatia, I., Kovács, D. P., Simm, G. N. C., Ortner, C., & Csányi, G. (2022). *MACE: Higher order equivariant message passing neural networks for fast and accurate force fields*. Advances in Neural Information Processing Systems, 35, 11423–11436. [https://doi.org/10.52202/068431-0830](https://doi.org/10.52202/068431-0830)

3. Batatia, I., Benner, P., Chiang, Y., Elena, A. M., Kovács, D. P., Riebesell, J., Advincula, X. R., Asta, M., Avaylon, M., Baldwin, W. J., Berger, F., Bernstein, N., Bhowmik, A., Bigi, F., Blau, S. M., Cărare, V., Ceriotti, M., Chong, S., Darby, J. P., … Csányi, G. (2025). A foundation model for atomistic materials chemistry. *The Journal of Chemical Physics, 163*(18), 184110. [https://doi.org/10.1063/5.0297006](https://doi.org/10.1063/5.0297006)

4. Cao, Y., Zhang, H., Song, F., Huang, T., Ji, J., Zhong, Q., Chu, W., & Xu, Q. (2018). UiO-66-NH2/GO Composite: Synthesis, Characterization and CO2 Adsorption Performance. *Materials*, *11*(4), 589. [https://doi.org/10.3390/ma11040589](https://doi.org/10.3390/ma11040589)

5. Jasmina Hafizovic Cavka, Søren Jakobsen, Unni Olsbye, Nathalie Guillou, Carlo Lamberti, Silvia Bordiga, Karl Petter Lillerud; A New Zirconium Inorganic Building Brick Forming Metal Organic Frameworks with Exceptional Stability. *Journal American Chemical Society* 22 October 2008; 130 (42): 13850–13851. [https://doi.org/10.1021/ja8057953](https://doi.org/10.1021/ja8057953)

6. Xia Chen, Yongjie Li, Qiang Fu, Hongyun Qin, Junnan Lv, Kun Yang, Qicheng Zhang, Hui Zhang, Ming Wang; An efficient modulated synthesis of zirconium metal–organic framework UiO-66. *RSC Adv.* 2022; 12 (10): 6083–6092. [https://doi.org/10.1039/d1ra07848h](https://doi.org/10.1039/d1ra07848h)

7. Gregory E. Cmarik, Min Kim, Seth M. Cohen, Krista S. Walton; Tuning the Adsorption Properties of UiO-66 via Ligand Functionalization. *Langmuir* 6 November 2012; 28 (44): 15606–15613. [https://doi.org/10.1021/la3035352](https://doi.org/10.1021/la3035352)

8. Dallmann, B., Saha, A., & Rosen, A. S. (2026). Predicting the thermodynamic limits of metal–organic framework metastability. *Journal of the American Chemical Society, 148*(19), 19487–19501. [https://doi.org/10.1021/jacs.5c20253](https://doi.org/10.1021/jacs.5c20253)

9. Stefano Dissegna, Pia Vervoorts, Claire L. Hobday, Tina Düren, Dominik Daisenberger, Andrew J. Smith, Roland A. Fischer, Gregor Kieslich; Tuning the Mechanical Response of Metal–Organic Frameworks by Defect Engineering. *Journal American Chemical Society* 19 September 2018; 140 (37): 11581–11584. [https://doi.org/10.1021/jacs.8b07098](https://doi.org/10.1021/jacs.8b07098)

10. Ethiraj, J., Albanese, E., Civalleri, B., Vitillo, J.G., Bonino, F., Chavan, S., Shearer, G.C., Lillerud, K.P. and Bordiga, S. (2014), Carbon Dioxide Adsorption in Amine-Functionalized Mixed-Ligand Metal–Organic Frameworks of UiO-66 Topology. ChemSusChem, 7: 3382-3388. [https://doi.org/10.1002/cssc.201402694](https://doi.org/10.1002/cssc.201402694)

11. Frenkel, D., & Smit, B. (2002). *Understanding Molecular Simulation: From Algorithms to Applications* (2nd ed.). Academic Press.

12. Jasuja, H., & Walton, K. S. (2013). Experimental Study of CO₂, CH₄, and Water Vapor Adsorption on a Dimethyl-Functionalized UiO-66 Framework. *The Journal of Physical Chemistry C*, 117(14), 7062–7068. [https://doi.org/10.1021/jp311857e](https://doi.org/10.1021/jp311857e)

13. Jin, X., Jablonka, K. M., Moubarak, E., Li, Y., & Smit, B. (2025). *MOFChecker: a package for validating and correcting metal–organic framework (MOF) structures*. Digital Discovery, 4(6), 1560–1569. [https://doi.org/10.1039/d5dd00109a](https://doi.org/10.1039/d5dd00109a)

14. Kandiah, M., Nilsen, M. H., Usseglio, S., Jakobsen, S., Olsbye, U., Tilset, M., Larabi, C., Quadrelli, E. A., Bonino, F., & Lillerud, K. P. (2010). *Synthesis and stability of tagged UiO-66 Zr-MOFs*. Chemistry of Materials, 22, 6632–6640. [https://doi.org/10.1021/cm102601v](https://doi.org/10.1021/cm102601v)

15. Kim, J. Y., Kang, J., Cha, S., Kim, H., Kim, D., Kang, H., Choi, I., & Kim, M. (2024). Stability of Zr-Based UiO-66 Metal–Organic Frameworks in Basic Solutions. *Nanomaterials*, *14*(1), 110. [https://doi.org/10.3390/nano14010110](https://doi.org/10.3390/nano14010110)

16. Kvaal, S. (2025). *Lecture Notes in Physical Chemistry II: Quantum Chemistry and Spectroscopy*. Chapter 17: The Born-Oppenheimer approximation. University of Oslo. [https://physchem.no/physchem_book/chapters-17-born-oppenheimer.html](https://physchem.no/physchem_book/chapters-17-born-oppenheimer.html)

17. Landrum, G. (2010). *RDKit: Open-source cheminformatics* [Computer software]. [https://www.rdkit.org/](https://www.rdkit.org/)

18. Larsen, A. H., Mortensen, J. J., Blomqvist, J., Castelli, I. E., Christensen, R., Dułak, M., Friis, J., Groves, M. N., Hammer, B., Hargus, C., Hermes, E. D., Jennings, P. C., Jensen, P. B., Kermode, J., Kitchin, J. R., Kolsbjerg, E. L., Kubal, J., Kaasbjerg, K., Lysgaard, S., … Jacobsen, K. W. (2017) *The atomic simulation environment—a Python library for working with atoms. Journal of Physics: Condensed Matter, 29(27), 273002 *[https://doi.org/10.1088/1361-648X/aa680e](https://doi.org/10.1088/1361-648X/aa680e)

19. Li, C., Ahlquist, M.S.G. MOFBuilder: automated end-to-end modeling of MOF dynamics for high-throughput screening. *npj Comput Mater* 12, 156 (2026). [https://doi.org/10.1038/s41524-026-02086-x](https://doi.org/10.1038/s41524-026-02086-x)

20. Liang, S., & Kang, X. (2026). Tuning CO2 Adsorption in Metal–Organic Frameworks via Metal-Ion and Ligand Modulation. *Crystals*, *16*(11), 721. [https://doi.org/10.3390/cryst16110721](https://doi.org/10.3390/cryst16110721)

21. Liu, B., Chen, X., Huang, N., Liu, S., Wang, Y., Lan, X., Wei, F., & Wang, T. (2023). Imaging the dynamic influence of functional groups on metal-organic frameworks. *Nat Commun* 14, 4835 (2023). [https://doi.org/10.1038/s41467-023-40590-6](https://doi.org/10.1038/s41467-023-40590-6)

22. Stephen L. Mayo, Barry D. Olafson, William A. Goddard; DREIDING: a generic force field for molecular simulations. *J. Phys. Chem.* 1 December 1990; 94 (26): 8897–8909. [https://doi.org/10.1021/j100389a010](https://doi.org/10.1021/j100389a010)

23. Medikonda, P. (2025). Comparative analysis of functional group effects on CO2, CH4, CO, and N2 adsorption in UiO-66 and its derivatives. *Separation Science and Technology*, *60*(6), 605–618. [https://doi.org/10.1080/01496395.2025.2452409](https://doi.org/10.1080/01496395.2025.2452409)

24. Mohamed, S. A., Zhao, D., & Jiang, J. (2023). Integrating stability metrics with high-throughput computational screening of metal–organic frameworks for CO₂ capture. *Communications Materials, 4*, 79[https://doi.org/10.1038/s43246-023-00409-9](https://doi.org/10.1038/s43246-023-00409-9)

25. Momma, K., & Izumi, F. (2011). VESTA 3 for three-dimensional visualization of crystal, volumetric and morphology data. Journal of Applied Crystallography, 44(6), 1272–1276. [https://doi.org/10.1107/S0021889811038970](https://doi.org/10.1107/S0021889811038970)

26. Müser, M. H., Sukhomlinov, S. V., & Pastewka, L. (2023). Interatomic potentials: achievements and challenges. *Advances in Physics: X*, *8*(1). [https://doi.org/10.1080/23746149.2022.2093129](https://doi.org/10.1080/23746149.2022.2093129)

27. Marzena Pander, Chiranjib Gogoi, Wojciech Bury; Gas Sorption Measurements in MOFs─A Tutorial for Beginners. *ACS Mater. Au* 8 July 2026; 6 (4): 657–670. [https://doi.org/10.1021/acsmaterialsau.6c00063](https://doi.org/10.1021/acsmaterialsau.6c00063)

28. Ong, S. P., Richards, W. D., Jain, A., Hautier, G., Kocher, M., Cholia, S., Gunter, D., Chevrier, V. L., Persson, K. A., & Ceder, G. (2013). Python Materials Genomics (pymatgen): A robust, open-source Python library for materials analysis. *Computational Materials Science, 68*, 314–319. [https://doi.org/10.1016/j.commatsci.2012.10.028](https://doi.org/10.1016/j.commatsci.2012.10.028).

29. OpenAI. (2026). *ChatGPT (GPT-5.6)* [Large language model]. [https://chatgpt.com/](https://chatgpt.com/)

30. Pham, T., & Space, B. (2020). Insights into the Gas Adsorption Mechanisms in Metal-Organic Frameworks from Classical Molecular Simulations. *Topics in Current Chemistry, 378*, 14. [https://doi.org/10.1007/s41061-019-0276-x](https://doi.org/10.1007/s41061-019-0276-x)

31. Ran, Y. A., Sharma, S., Balestra, S. R. G., Li, Z., Calero, S., Vlugt, T. J. H., Snurr, R. Q., & Dubbeldam, D. (2024). RASPA3: A Monte Carlo code for computing adsorption and diffusion in nanoporous materials and thermodynamics properties of fluids. *The Journal of Chemical Physics, 161*(11) Article 114106. [https://doi.org/10.1063/5.0226249](https://doi.org/10.1063/5.0226249)

32. A. K. Rappe, C. J. Casewit, K. S. Colwell, W. A. Goddard, W. M. Skiff; UFF, a full periodic table force field for molecular mechanics and molecular dynamics simulations. *Journal American Chemical Society* 1 December 1992; 114 (25): 10024–10035. [https://doi.org/10.1021/ja00051a040](https://doi.org/10.1021/ja00051a040)

33. Sven M. J. Rogge, Pascal G. Yot, Jannick Jacobsen, Francesco Muniz-Miranda, Steven Vandenbrande, Jonas Gosch, Vanessa Ortiz, Ines E. Collings, Sabine Devautour-Vinot, Guillaume Maurin, Norbert Stock, Veronique Van Speybroeck; Charting the Metal-Dependent High-Pressure Stability of Bimetallic UiO-66 Materials. *ACS Materials Lett.* 6 April 2020; 2 (4): 438–445. [https://doi.org/10.1021/acsmaterialslett.0c00042](https://doi.org/10.1021/acsmaterialslett.0c00042)

34. Rogge, S. M. J., Wieme, J., Vanduyfhuys, L., Vandenbrande, S., Maurin, G., Verstraelen, T., Waroquier, M., & Van Speybroeck, V. (2016). Thermodynamic Insight in the High-Pressure Behavior of UiO-66: Effect of Linker Defects and Linker Expansion. *Chemistry of Materials, 28*(16), 5721–5732. [https://doi.org/10.1021/acs.chemmater.6b01956](https://doi.org/10.1021/acs.chemmater.6b01956)

35. Shanno, D. F. (1970). Conditioning of quasi-Newton methods for function minimization. *Mathematics of Computation, 24*(111), 647–656. [https://doi.org/10.1090/S0025-5718-1970-0274029-X](https://doi.org/10.1090/S0025-5718-1970-0274029-X)

36. Greig C. Shearer, Sachin Chavan, Silvia Bordiga, Stian Svelle, Unni Olsbye, Karl Petter Lillerud; Defect Engineering: Tuning the Porosity and Composition of the Metal–Organic Framework UiO-66 via Modulated Synthesis. *Chem. Mater.* 14 June 2016; 28 (11): 3749–3761. [https://doi.org/10.1021/acs.chemmater.6b00602](https://doi.org/10.1021/acs.chemmater.6b00602)

37. Sumida, K., Rogow, D. L., Mason, J. A., McDonald, T. M., Bloch, E. D., Herm, Z. R., Bae, T.-H., & Long, J. R. (2012). *Carbon dioxide capture in metal–organic frameworks*. Chemical Reviews, 112(2), 724–781. [https://doi.org/10.1021/cr2003272](https://doi.org/10.1021/cr2003272)

38. Thommes, M., Kaneko, K., Neimark, A. V., Olivier, J. P., Rodríguez-Reinoso, F., Rouquerol, J., & Sing, K. S. W. (2015). *Physisorption of gases, with special reference to the evaluation of surface area and pore size distribution (IUPAC Technical Report)*. Pure and Applied Chemistry, 87(9–10), 1051–1069. [https://doi.org/10.1515/pac-2014-1117](https://doi.org/10.1515/pac-2014-1117)

39. Trickett, C. A., Gagnon, K. J., Lee, S., Gándara, F., Bürgi, H.-B., & Yaghi, O. M. (2015). Definitive molecular level characterization of defects in UiO-66 crystals. *Angewandte Chemie International Edition, 54*, 11162–11167. [https://doi.org/10.1002/anie.201505461](https://doi.org/10.1002/anie.201505461)

40. Valenzano, L., Civalleri, B., Chavan, S., Bordiga, S., Nilsen, M. H., Jakobsen, S., Lillerud, K. P., & Lamberti, C. (2011). *Disclosing the complex structure of UiO-66 metal organic framework: A synergic combination of experiment and theory*. Chemistry of Materials, 23(7), 1700–1718. [https://doi.org/10.1021/cm1022882](https://doi.org/10.1021/cm1022882)

41. Hui Wu, Yong Shen Chua, Vaiva Krungleviciute, Madhusudan Tyagi, Ping Chen, Taner Yildirim, Wei Zhou; Unusual and Highly Tunable Missing-Linker Defects in Zirconium Metal–Organic Framework UiO-66 and Their Important Effects on Gas Adsorption. *Journal American Chemical Society* 17 July 2013; 135 (28): 10525–10532. [https://doi.org/10.1021/ja404514r](https://doi.org/10.1021/ja404514r)

42. Jingyun Ye, Matthew Neurock, Donald G. Truhlar; Effect of Missing-Linker Defects on CO2 Hydrogenation to Methanol by Cu Nanoparticles in UiO-66. *J. Phys. Chem. C* 11 August 2022; 126 (31): 13157–13167. [**https://doi.org/10.1021/acs.jpcc.2c03145**](https://doi.org/10.1021/acs.jpcc.2c03145)

43. Shima Zainal, Ahmed Alsudani, Ralph W. Adams, Mathias Nilsson, Xiaolei Fan, Carmine D’Agostino; Exploring the effect of molecular size and framework functionalisation on transport in metal–organic frameworks using pulsed-field gradient nuclear magnetic resonance. *Phys. Chem. Chem. Phys.* 2024; 26 (26): 18276–18284. [https://doi.org/10.1039/d4cp00447g](https://doi.org/10.1039/d4cp00447g)
