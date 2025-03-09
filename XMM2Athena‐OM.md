###    notes on the further processing, classification, and variability studies

**Under development!!!**

# Intro

The input catalogue is the XMM-Newton Optical Monitor SUSS catalogue (version 5.0 initially, https://www.cosmos.esa.int/web/xmm-newton/om-catalogue), produced by the European Space Astronomy Centre (ESAC, Madrid, Spain). We refer to the ESA web page for a description of the columns in the main and summary of observations extensions of the catalogue fits file. Up to, and including version 5 the SUSS was produced using bespoke software. The later versions are based on the standard SAS processing. A refereed paper on the first version can be found in [Page M.J. et al. (2012)](http://adsabs.harvard.edu/abs/2012MNRAS.426..903P). 

# Software

We used **TopCat** and its scripting language **Stilts**.

For processing **Stilts** we either used shell scripts (**bash** or **sh**) or embedded the command in **python** using the **os.system()** call. 
 

# Producing a single source catalogue for the SUSS

The SUSS main catalogue lists for each observation source positions, but the epoch of observation is only accessible through the link to the Summary of observations. This saves space optimising the catalogue size. To ease processing the epoch of the observation is first added to each source observation of the main catalogue. 

# Preparation of a subset of Gaia DR3 

with proper motions (PM) larger than 25 milli-arcseconds per year. The XMM-Newton mission just celebrated its 25-year since launch (Dec 10, 1999-2024), so stars with a proper motion of that limit have moved by now 0.625 arc seconds. That is close to, but smaller than, the positional accuracy of XMM-OM sources which is in the range 0.5 to 2.5 arcseconds based on (a later) position match of SUSS 5.0 to the Gaia DR3 sources after placing them on the same epoch. 

### example of retrieval of the high PM data 

    go to: https://gea.esac.esa.int/archive/ ,log in to your account and 
    in "advanced ADL" select from the gaia DR3 catalogue all sources with PM>25

    SELECT TOP 30100100 gaia_source.designation,gaia_source.source_id,gaia_source.ra,
    gaia_source.ra_error,gaia_source.dec,gaia_source.dec_error,gaia_source.parallax,
    gaia_source.parallax_over_error,gaia_source.pm,gaia_source.pmra,gaia_source.pmra_error,
    gaia_source.pmdec,gaia_source.pmdec_error,gaia_source.phot_g_mean_mag,gaia_source.bp_rp,
    gaia_source.bp_g,gaia_source.g_rp,gaia_source.non_single_star
    FROM gaiadr3.gaia_source 
    WHERE (gaiadr3.gaia_source.pm>=25.0)

    download the result to get => gaiadr3_highpm


# Matching method

There are several algorithms/methods available. One is provided by the CDS within TopCat/Stilts and is based on distance between sources. A more sophisticated method also includes source density in the field in order to assign a probability of a good match, and this is Francois-Xavier Pineauxs [Xarches/Arches](http://serendib2023.astro.unistra.fr/ARCHESWebService/XMatchARCHES), while johannes Buchners [nway](https://github.com/JohannesBuchner/nway) is a Bayesian matching code which allows inclusion of other priors. We used for the SUSS 5.0 matching the "Arches" method which involved uploading for each _obsid_ the sources in SUSS and in the Gaia subset with PM. 
Matches with a probability of match > 0.5 were selected. This method was used for producing the work under the XMM2Athena project.

This method proved to be time-consuming: many uploads, repeats for overlapping pointings, service interruptions requiring restarts. Therefore, for future work the matching was implemented using the CDS Xmatch method, selecting all obsids within an epoch range of 0.1 year, and combining obsids with the same pointing within some pointing tolerance. 

## Example 

    you will need python installed, with packages astropy, cdshealpix

    decide on your directory structure

    download SUSS (search for XMM SUSS download)

    make a tests directory to check if it all works

    in the tests directory create a SUSS subset putting make_testset.sh 
    and add_summary_to_srclist.py there and running make_testset.sh.
    make_testset.sh may need editing of the locations for files and directories

    Download the subset from Gaia DR3+ with PM >25 mas/y (see example in match2gaiadr3_positions2Epoch2000.py

    In single_source match2gaiadr3_positions2Epoch2000.py edit the locations in the 
    Global section and any other parameters that need  adjustment

    run in ipython:

    >ipython
    >from single_source import match2gaiadr3_positions2Epoch2000 as mat
    >mat.mainx()
    >x = mat.finalise()
    >x.stilts_process()

    The matching radius has been set to 2.5" because after that the number 
    of false positives starts to increase. 

    The result is a fits file for each slice of epoch. With that set to 0.1 yr, for 
    20 years there are 200 files. Each has two extensions, one for the matches that 
    have PM > 25 mas/yr and another where there was no match. 

    The processing of the whole suss6.2 takes about 16 hours on a MacBook Pro; for the 
    test data set it is minutes at most. 

    you will get for each epoch period a file cat_out_yyyy.y.fits and these are initially
    combined in match_all.fits and nomatch_all.fits. Next these are all matched to 
    the cds gaia DR3 using xmatch, giving gaia_pm_match.fits and gaia_no_pm_match.fits:

       The gaia_pm_match.fits had both some columns from the match to the local 
       high PM gaia dr3 catalogue which was used to compute the Epoch 2000 positions 
       (J2000) and the match. Comparing the PM from the initial match to the CDS 
       match gives a few discrepancies which are flagged in column mismatchedPM.

    After removal from the columns from the initial high PM file match, both files 
    are combined into sussxgaiadr3_ep2000.fits. 

    sussxgaiadr3_ep2000.fits has duplicate entries for sources observed in multiple epoch 
    and is now used as input to create a single source catalogue.

The creation of the single source catalogue is done in two steps. In the first step 
for each source name "IAUNAME" the observations of that source are collected. 
The observed magnitudes are use to derive the median magnitude excluding observations
where there are some with data quality flag =0 (good) and just using the good quality 
ones. If there are no good quality ones the median is taken anyway. This is done on a 
filter by filter basis.

For those with multiple observations (_NOBS) the chi-squared is computed and listed along 
with the number of observations. Those are regardless of quality. A separate chi-squared-reduced 
(chi-squared/(Nobs(q=0)-1)) is computed using only the good quality observations. 

Finally, the quality flags were ordered in a hopefully better order of importance for deciding 
on the quality flag to assign to the median magnitude. However, the flag order was restored to that 
used for the main SUSS catalogue.

The results are written to a table in csv format. 

For the suss test data set of 7279 observations, 2589 single sources were thus found. 

    In [4]: from single_source import single_source_cat_v2 as ssc

    In [5]: ssc.mainsub(ssc.chunk)
    reading /Volumes/DATA11/data/catalogs/test/sussxgaiadr3_ep2000.fits ...

    the result is then in /Volumes/DATA11/data/catalogs/test/sussxgaiadr3_ep2000_singlerecs.csv

Next we remove a lot of columns that came along with the match to GaiaDR3 : 

    ./stilts_trim_gaia_cols.csh   sussxgaiadr3_ep2000_singlerecs_stage2.csv 
    mv single_source_cat_trimmed.fits singlesourcecat2.fits

However, a few sources may have had such a large proper motion and have been observed far
enough apart in time to have been given multiple "IAUNAME" identifiers. So we can run another 
script to find those sources with the same position at Epoch2000 but with different IAUNAME. 

    In [24]: from single_source import single_source_cat_mergepm_v2 as ssc2
    In [24]: ssc2.mainsub2(ssc2.chunk)

The latter takes about 2 hours for SUSS, mainly because all records are rewritten in csv format. 
To speed up the low and high PM sources can be processed apart. The code has been prepared for that.

A new column has been added called "mismatchedPM" with a flag 1,2,or 3, with flag set to 1 for a mismatch 
of the SUSS source to a Gaia high PM source, and then a different Gaia source when doing the 
full catalogue match to Gaia; set to 2 for high PM sources that were not associated with another 
SUSS ID/IAUNAME (using a clustering algorithm), and 3 for high PM sources which were found to have 
observations with multiple ID/IAUNAME and only one IAUNAME was kept. 

This runs on the test or SUSS catalogue with input "sussxgaiadr3_ep2000_singlerecs.fits" and
output "sussxgaiadr3_ep2000_singlerecs_stg2.fits" (after a join of the low and high PM results.) 
See also the global section in the python code single_source.single_source_cat_mergepm_v2.py, but 
there were some upgrades needed due to changes to the Python and Numpy so to be sure will 
depends on running on the whole catalogue. A recent improvement has been to match high PM 
sources with different IDs/IAUNAMEs using a clustering approach matching PM and position. 


## ancillary data

We decided to make colour indices (differences in magnitudes in different bands) key parameters for our classification. They are namely independent of distance and so will not produces a bias. To accomplish the broadest spectral coverage we therefore included the redder bands of several surveys. For these a typical positional accuracy of 3 arcseconds has been adopted for providing a match to SUSS.  

First we use CDS Xmatch to Pan-Stars DR1.1, SkyMapper DR4, VISTA VHS and VISTA VIKING DR2, UKIDSS GCS, UKIDSS DR9, UKIDSS LAS DR9,
UKIDSS DXS DR9, UKIDSS GPS DR6, and AllWise (assumes input file is singlesource2.fits) For SUSS that took about 20 minutes:

    /bin/csh ~/bin/stilts_match_suss_to_PS_SM_UKIDSS_VISTA_AllWISE.csh

We do not get a match of the test set with any UKIDSS, and VISTA VIKING, so the output is a file for each match: 
SUSS_PS.fits, SUSS_GCS.fits SUSS_SM.fits SUSS_VHS.fits SUSS_WIS.fits 

These need to be merged. This is best done for the whole SUSS. First work with the UKIRT data:

    /bin/csh ~/bin/UKIRT_augment.csh

This script takes nearly 6 hours on a Macbook Pro, mainly because the fast method to match to CDS catalogue (Xmatch) does not yield 
the Petrosian magnitudes. The rest is pretty fast.

    /bin/csh ~/bin/VISTA_merge.csh
    /bin/csh ~/bin/concat_data_v2.csh
    /bin/csh ~/bin/Vega_to_AB.csh

Assuming here all the scripts have been put into the path, like in~/bin. Note that the scripts require edits to make sure the 
topcat/stilts calls are pointing to the right app. Also, the input catalogue and output catalogue file names should be updated.

[to do notes: merge the sussxgaiadr3_ep2000_singlerecs_stg2.fits with SUSS_aug_v5AB.fits -> SUSS_single_source_cat_aug.fits; modify, then run stilts_joined_mags.py; write stilts scripts to load 'class' column]

# Source classification 

For the classification of sources into three categories, namely stars, quasi-stellar objects (QSO) and galaxies, we have chosen a conservative approach. Instead of using the most commonly adopted machine learning methods, we use the Naive Bayes Optimized Inference (CLAXBOI) as implemented for X-rays by [Hugo Tranin](https://github.com/htranin/classificationXray) with appropriate modifications, using mainly the **classify_new.py** module. We provided training sets for each category as detailed below. 

## training sets

For the extragalactic sources we used spectroscopic identifications from matching to the SDSS-16. Only the highest quality identifications in the SDSS catalogue with spectroscopic redshift zsp were used with sdss_cl flag set for galaxies or pointlike for QSO. We required zsp/error > 30 and quality=2 or 3. 

For the stars we used sources matched to Gaia DR3 with significant proper motions with position difference < 1.5 arcsec at the observed epoch. Sources with a large relative PM error were excluded, with PM/error > 30 while requiring also PM > 30 mas/yr. 
Examining this set we find sources in the parallax range from 0.1 to 90 mas/yr, 
with the majority at distances ranging from 10 pc to 2 kpc, and a few up to 10kpc.
The source brightness ranges from 23 > UVW1 > 12, 23 > U < 12, and 21 < z < 7.
SIMBAD identified one source as QSO and 4 as AGN, though these have significant 
proper motion and parallax, so likely are misidentifications. 
The spectral types are available from SIMBAD for about a sixth of objects, and 
inspection showed that those are stellar types and include O and B stars.

At this point we should point out that the ancillary data discussed below often do not go as deep (do not include the faintest sources) as the SUSS 5.0 data. This applies also to the ancillary data for the training set.  

A column named 'class' needs to be added to the augmented single source catalogue as this is required by CLAXBOI which has either 
no value, or 0 for a star, 1 for a QSO, and 2 for a galaxy. Do that in the following way. 

   xxxx
   xxxx

## details on the single source catalogue (needs update)

Recap: In order to create a catalogue with just one row for each object/source, the data for those 
sources with multiple rows (observations) were combined. Since this involved the 
magnitudes and errors for the six OM filters, a weighted mean was computed based on 
the magnitude errors by weighting by its variance. In addition, for variable sources 
the spread in magnitudes was compared to the errors in the measured magnitudes to 
produce an indication of variability in the form of the chi-squared. This chi-squared however 
includes also observations flagged as having quality problems. The combination was made on the basis of the 
IAUNAME designation of each object.

A few objects in the catalogue had multiple IAUNAME designations due to their proper 
motion, and those were combined as well in a second iteration.

The single source catalogue was then further augmented by matching within 3.0 arcseconds 
with the Pan-STARRS, SkyMapper, UKIDS, and VIRGO catalogues, and adding magnitudes and 
errors for many bands. Included were V, u, g, r, i, z, J, H, K, and WISE W1,W2,W3,W4 
bands, all, if necessary, converted to the AB magnitudes system. 

We have the following statistics 

   total number of SUSS 5.0 objects: 5,965,241

    band(***)  number   variable(*)
    ------- --------- -------- 
    OM_UVW2   270,669   56,196
    OM_UVM2   605,380   98,213
    OM_UVW1 3,032,806  539,293
    OM_U    1,787,315  268,583
    OM_B    1,047,292  191,788
    OM_V    1,530,269  300,549(**)
    u_M     2,350,623
    g_M     3,299,500
    r_M     3,450,347
    i_M     3,310,077
    z_M     3,243,624
    y_M     2,312,799
    J_M     1,199,976
    H_M       206,977
    K_M     1,032,516
    WISE_W1 1,793,060
    WISE_W2 1,793,069
    WISE_W3 1,791,815
    WISE_W4 1,792,226


    Notes:
    (*) the variability is based on 
    (**) most objects with the OM_V variable flag have no entry in Gaia DR3 (only 4,144 have);
        It should be noted that the OM V magnitude distribution is not anomalous. This 
        suggests 19.6% of sources are not in the Gaia DR3 due to variability. 
    (***) Numbers from merged PanSTARRS, SkyMapper, UKIDS, VIRGO, and SDSS have _M.

"XMMOM_SUSS5.0_Sources_v0_1_aug.fits": Of the total, 1.345,077 objects only have OM 
magnitudes; Of those. only 2872 have a Gaia DR3 counterpart. This is only 0.21%, which is 
mostly due to the brightness limit of Gaia being 21 and otherwise suggesting
that these 1,342,205 UV sources are UV-bright. Saved in uv_bright_sources.fits: one sees 
two components on the sky plot, one evenly distributed, another with clumps in a few  
spots, like for the LMC and SMC, and the CDFS.   A UV colour-colour plot shows that these 
UV sources are centered on colours uvw2-uvm2 = 0.1, uvm2-uvw1 = 0.25. Therefore these are 
likely not stars. 
[uv_bright_sources.fits subset from XMMOM_SUSS5.0_Sources_v0_1_traininginput.fits, the 
latter which was made by computing mean magnitudes and colours and adding a class 
(stars:0, QSO:1, galaxies:2) for the training sets and was a further enhancement 
from XMMOM_SUSS5.0_Sources_v0_1_aug.fits (on Atrium)]









###### this wiki is in progress. More will be added. #####


# Variable sources

    first extract the set of light curves for selected sources
    
    The selection criteria are:
       1. data quality good: <band>_quality_flag=0
       2. more than 5 good quality observations
       3. distance to nearest source > 6"
       4. chi-squared-reduced > 5
 
    June 2024
    So far, we have selected transients based on Nobs and Chi2-reduced, but not selected 
    on whether the source was detected in the OM processing as extended or pointlike. 
    That is important because extended sources are measured using isophotal photometry, 
    and that depends on the exposure time, where the longer exposures exhibit the fainter 
    outer regions of galaxies. So in the next part we collect the relevant observations 
    for each source, but then deselect those which have less than 10 pointlike 
    observations. 
    
    25 July 2024 forced chi2 to use only qual=0 data 
    band, all $N(qual=0) > 10$ & 4N(qual=0)>10$ + $\chi^2_red(qual=0) > 6$ \\
    uvw2 &   4066 &   48 \\
    uvm2 &   3533 &   24 \\
    uvw1 &  23095 &  430 \\
    u    &  13549 &  275 \\
    b    &  14399 &  163 \\
    v    &  15970 &  168 \\
    all  &  74612 & 1108 \\
    
    29Aug 2024: using XMM-OM-SUSS5.0ep_singlerecs_v4_classified_v6.fit... and selecting 
    UVW2_CHISQ/UVW2_NOBS>5&UVW2_SRCDIST>6&UVW2_QUALITY_FLAG==0&UVW2_NOBS>5|UVM2_CHISQ/UVM2_NOBS>5&UVM2_SRCDIST>6&UVM2_QUALITY_FLAG==0&UVM2_NOBS>5|UVW1_CHISQ/UVW1_NOBS>5&UVW1_SRCDIST>6&UVW1_QUALITY_FLAG==0&UVW1_NOBS>5|U_CHISQ/U_NOBS>5&U_SRCDIST>6&U_QUALITY_FLAG==0&U_NOBS>5|B_CHISQ/B_NOBS>5&B_SRCDIST>6&B_QUALITY_FLAG==0&B_NOBS>5|V_CHISQ/V_NOBS>5&V_SRCDIST>6&V_QUALITY_FLAG==0&V_NOBS>5
    I obtain 10,632 sources
    But.. SimbadxSUSS5_variable_sources.fits (V8) only has 3448 records. Writing to 
    SimbadxSUSS5_variable_sources_alternate.fits in var_lc
    My code recalculates Chi2red and then the number of sources with chi2red>5 drops to 
    3448 sources

      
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

