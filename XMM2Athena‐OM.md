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

Some of the sources have now multiple magnitude measurements from the various surveys which we merge by weighted averaging in 

    /bin/csh ~/bin/stilts_joined_mags.csh 

which calls also the python script of the same name, and with inputs sussxgaiadr3_ep2000_singlerecs_stg2.fits and SUSS_aug_v5AB.fits and output  SUSS_single_source_cat_aug.fits
During this step some columns are removed from the individual surveys, while also some columns are added for use in the classification.


# Source classification 

The columns added for the classification are colours 

      uvw2 - uvm2
      uvw1 - u
      uvw1 - Gaia G
      WISE W2 - W1
      Gaia G - WISE W1
      BP - RP 

while a new column is defined that takes advantage of the different PSF in Gaia and groundbased filters to target extended sources

      Gaia_extended 

defined in stilts as 

      '((BII>10.0)||(BII<-10.0))&&(gmag_M<19.0)&&!(ra2000Ep<500.0)?(20.0-gmag_M):((gmag_M>0.0)?(Gmag-gmag_M):(Gmag-V_AB_MAG))';

Finally, use the stilts script "add_class.csh" to create a 'class' column in the catalogue: input SUSS_Gaia_aug_V5AB.fits, output SUSS_Gaia_aug_V5ABc.fits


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

A column named 'class' needed to be added to the augmented single source catalogue as this is required by CLAXBOI which has either 
no value, or 0 for a star, 1 for a QSO, and 2 for a galaxy. Do that in the following way. 


## Variable sources

We first extract the set of light curves for selected sources
    
The main selection criteria are:

       1. data quality good: <band>_quality_flag=0
       2. more than 5 good quality observations
       3. distance to nearest source > 6"
       4. chi-squared-reduced > 5

The processing is done in two stages in xmm2athena.py. The first, preprocessing(), and the second post_process_variables1(), while the processing parameters are defined in the first 68 lines if xmm2athena.py. 
To start processing after editing xmm2athena with correct paths, assuming the directory for the variables is var_lc, (note the processing creates many files):

       ipython --pylab
       import xmm2athena as xmm
       X1 = xmm.preprocessing()
       X2 = xmm.post_process_variables1()

Several issues are addressed on the way, like possible double entries for an obsid (SUSS 5). Another is that during the retrieval of all observations for a source directly from the SUSS catalogue, observations with lesser quality a reintroduced into the analysis. At two points these are being filtered back out so that we only obtain data of good quality. 

The output from these processes is a fits file for each variable source. The fits file includes all observations, also the ones of lesser quality, but that information is retained in the table extension. 

Next we want to make a plot for each of the fits files/sources. The June 2025 software filters out all data not quality zero (good). In the terminal shell do: 

       Example of use: 

       ipython --pylab
       from astropy.table import Table
       cd var_lc
       ls -1 *.fits > allfiles.txt
       vi allfiles.txt <= add first row "name"
       t = Table.read('allfiles.txt',format='ascii')
       from cats import xmm2athena as xmm2
       for ff in t['name'][0:10]:
            xmm2.plot_lc(ff) 



## possible further work can be that in stilts you match this to Simbad 
    
      select from Simbad/Main_type the variable types identified

      main_type=="QSO"|main_type=="AGN"|main_type=="BLLAC"|main_type=="Blazar"|
      main_type=="SN"|main_type=="**"|main_type=="EB*"|main_type=="Cepheid"|
      main_type=="AeBe"|main_type=="BYDra"|main_type=="Eruptive"|main_type=="XRB"|
      main_type=="LPV"|main_type=="Mira"|main_type=="OrionV"|main_type=="Nova"|
      main_type=="Pulsating*"|main_type=="Pulsar"|main_type=="Variable"|
      main_type=="HMXB"|main_type=="RRLyr"|main_type=="Rotation"|
      main_type=="SpBinaries"|main_type=="Symbiotic*"|main_type=="YSO"|


