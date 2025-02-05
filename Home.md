
![](https://github.com/PaulKuin/xmm2athena-OM/blob/main/ucl%20logo.png)
Welcome to the xmm2athena-OM wiki!

# Intro

The input catalogue is the XMM-Newton Optical Monitor SUSS catalogue (version 5.0 initially, https://www.cosmos.esa.int/web/xmm-newton/om-catalogue), produced by the European Space Astronomy Centre (ESAC, Madrid, Spain). We refer to the ESA web page for a description of the columns in the main and summary of observations extensions of the catalogue fits file. Up to, and including version 5 the SUSS was produced using bespoke software. The later versions are based on the standard SAS processing. A refereed paper on the first version can be found in [Page M.J. et al. (2012)](http://adsabs.harvard.edu/abs/2012MNRAS.426..903P). 

# Software

We used **TopCat** and its scripting language **Stilts**.

For processing **Stilts** we either used shell scripts (**bash** or **sh**) or embedded the command in **python** using the **os.system()** call. 
 

# Producing a single source catalogue for the SUSS

The SUSS main catalogue lists for each observation source positions, but the epoch of observation is only accessible through the link to the Summary of observations. This saves space optimising the catalogue size. To ease processing the epoch of the observation is first added to each source observation of the main catalogue. 

# Preparation of a subset of Gaia DR3 

with proper motions (PM) larger than 25 milli-arcseconds per year. The XMM-Newton mission just celebrated its 25-year since launch (Dec 10, 1999-2024), so stars with a proper motion of that limit have moved by now 0.625 arc seconds. That is close to, but smaller than, the positional accuracy of XMM-OM sources which is in the range 0.5 to 2.5 arcseconds based on (a later) position match of SUSS 5.0 to the Gaia DR3 sources after placing them on the same epoch. 

# Matching method

There are several algorithms/methods available. One is provided by the CDS within TopCat/Stilts and is based on distance between sources. A more sophisticated method also includes source density in the field in order to assign a probability of a good match, and this is Francois-Xavier Pineauxs [Xarches/Arches](http://serendib2023.astro.unistra.fr/ARCHESWebService/XMatchARCHES), while johannes Buchners [nway](https://github.com/JohannesBuchner/nway) is a Bayesian matching code which allows inclusion of other priors. We used for the SUSS 5.0 matching the "Arches" method which involved uploading for each _obsid_ the sources in SUSS and in the Gaia subset with PM. 
Matches with a probability of match > 0.5 were selected. This method was used for producing the work under the XMM2Athena project.

This method proved to be time-consuming: many uploads, repeats for overlapping pointings, service interruptions requiring restarts. Therefore, for future work the matching was implemented using the CDS Xmatch method, selecting all obsids within an epoch range of 0.1 year, and combining obsids with the same pointing within some pointing tolerance. 

## Example 
    test
    test

    more test

    more test

# Source classification 

For the classification of sources into three categories, namely stars, quasi-stellar objects (QSO) and galaxies, we have chosen a conservative approach. Instead of using the most commonly adopted machine learning methods, we use the Naive Bayes Optimized Inference (CLAXBOI) as implemented for X-rays by [Hugo Tranin](https://github.com/htranin/classificationXray) with appropriate modifications, using mainly the **classify_new.py** module. We provided training sets for each category as detailed below.

## training sets

For the extragalactic sources we used spectroscopic identifications from matching to the SDSS-16. Only the highest quality identifications in the SDSS catalogue were used with sdd_cl 2 or 3. Any selected objects with significant PM were removed as they are likely Galactic.

For the stars we used sources matched to Gaia DR3 with significant proper motions with position difference < 1.5 arcsec at the observed epoch. Sources with a large relative PM error were excluded, with PM/error > 30 while requiring also PM > 30 mas/yr. 
Examining this set we find sources in the parallax range from 0.1 to 90 mas/yr, 
with the majority at distances ranging from 10 pc to 2 kpc, and a few up to 10kpc.
The source brightness ranges from 23 > UVW1 > 12, 23 > U < 12, and 21 < z < 7.
SIMBAD identified one source as QSO and 4 as AGN, though these have significant 
proper motion and parallax, so likely are misidentifications. 
The spectral types are available from SIMBAD for about a sixth of objects, and 
inspection showed that those are stellar types and include O and B stars.

At this point we should point out that the ancillary data discussed below often do not go as deep (do not include the faintest sources) as the SUSS 5.0 data. This applies also to the ancillary data for the training set. 


## ancillary data

We decided to make colour indices (differences in magnitudes in different bands) key parameters for our classification. They are namely independent of distance and so will not produces a bias. To accomplish the broadest spectral coverage we therefore included the redder bands of several surveys. For these a typical positional accuracy of 3 arcseconds has been adopted for providing a match to SUSS 5.0. The  












###### this wiki is in progress. More will be added. #####


# Variable sources

    first extract the set of light curves for selected sources
    
    The selection criteria are:
       1. data quality good: <band>_quality_flag=0
       2. more than 5 good quality observations
       3. distance to nearest source > 6"
       4. chi-squared-reduced > 5
       
    mkdir var_lc
    
    do in ipython:
    from cats import xmm2athena as xmm2
    xmm2.make_file_variable(band='uvw2',chi2_red_min=5.,minnumber=5,min_srcdist=6.)
    xmm2.make_file_variable(band='uvm2',chi2_red_min=5.,minnumber=5,min_srcdist=6.,chatter=3)
    xmm2.make_file_variable(band='uvw1',chi2_red_min=5.,minnumber=5,min_srcdist=6.,chatter=3)
    xmm2.make_file_variable(band='u',chi2_red_min=5.,minnumber=5,min_srcdist=6.,chatter=3)
    xmm2.make_file_variable(band='b',chi2_red_min=5.,minnumber=5,min_srcdist=6.,chatter=3)
    xmm2.make_file_variable(band='v',chi2_red_min=5.,minnumber=5,min_srcdist=6.,chatter=3)
   
    found 3448 sources (w2:263,m2:150,w1:1278,u:702,b:506,v:549)  
    
    where def make_file_variable( band='uvw1', minnumber=10, maxnumber=1000, 
         chi2_red_min=5., 
         inputdir='/Volumes/DATA11/data/catalogs/suss_gaia_epic/v3/',
            ##inputcat="XMM-OM-SUSS5.0ep_singlerecs_v4_classified_v6xSIMBAD.fits.gz",
         inputcat="XMM-OM-SUSS5.0ep_singlerecs_v4_classified_v6.fits",
         selectrecs=[0,60000000.], plotit=False, onlyqualzero=False,
         min_srcdist=6.0,
         chatter=2):
   
    in shell do: 
    cd var_lc
    ls -1  *.fits > allsources.txt
    
    in topcat edit allsources.txt:
    topcat: new col; test=split(col1,"_"); name=concat(test[0]," ",test[1])
    rename col1 filename
    
    Select all sources in 
        inputcat="XMM-OM-SUSS5.0ep_singlerecs_v4_classified_v6.fits",
    which match allsources.txt (but need to replace _ with " " in name
        match with all from allsources.txt: name , filename 
        => SimbadxSUSS5_variable_sources_v8.fits
    use "best match for each table 1 row" and "all from 1"     
    
    match this to CDS/GaiaVarSumm to find matches to Gaia variables 
    add column GaiaVar after using a match to Gaia Var in topcat and retaining the 
        object variable classification, and Gmagmean for selection as GaiaVar
    add column SimbadVar for the match to Simbad variables (see below for the selection)
    --> 268 vars (out 3448) 7.7%
    
    match this to Simbad 
    
    select from Simbad/Main_type the variable types identified by Ada
    main_type=="QSO"|main_type=="AGN"|main_type=="BLLAC"|main_type=="Blazar"|
    main_type=="SN"|main_type=="**"|main_type=="EB*"|main_type=="Cepheid"|
    main_type=="AeBe"|main_type=="BYDra"|main_type=="Eruptive"|main_type=="XRB"|
    main_type=="LPV"|main_type=="Mira"|main_type=="OrionV"|main_type=="Nova"|
    main_type=="Pulsating*"|main_type=="Pulsar"|main_type=="Variable"|
    main_type=="HMXB"|main_type=="RRLyr"|main_type=="Rotation"|
    main_type=="SpBinaries"|main_type=="Symbiotic*"|main_type=="YSO"|
           or:
main_type=="QSO"|main_type=="AGN"|main_type=="BLLAC"|main_type=="Blazar"|main_type=="SN"|main_type=="**"|main_type=="EB*"|main_type=="Cepheid"|main_type=="AeBe"|main_type=="BYDra"|main_type=="Eruptive"|main_type=="XRB"|main_type=="LPV"|main_type=="Mira"|main_type=="OrionV"|main_type=="Nova"|main_type=="Pulsating*"|main_type=="Pulsar"|main_type=="Variable"|main_type=="HMXB"|main_type=="RRLyr"|main_type=="Rotation"|main_type=="SpBinaries"|main_type=="Symbiotic*"|main_type=="YSO"

    
    -> 174 variables (out of 3448) much overlap with GaiaVar
    add SimbadVar, GaiaVar boolean columns
    
    save the catalogue file:
        => SimbadxSUSS5_variable_sources_vXX.fits

