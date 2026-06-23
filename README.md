 Multi-date Sentinel-2 imagery acquired on 18, 21, and 23 January 2022 was used to map flood extent during a highly cloud-affected period. 
  Cloud and cloud-shadow detection was performed using native Sentinel-2 Surface Reflectance imagery, exploiting the Scene Classification 
  Layer to identify and mask cloud- and shadow-contaminated pixels. The resulting clear-sky mask was then applied to a super-resolution (1 m) 
  harmonised Sentinel-2 product to retain high spatial detail while ensuring consistent cloud and shadow removal. Remaining data gaps in the 18 January
  image were filled using temporally adjacent cloud-free observations, following a priority-based approach that preserved observations closest to the 
  flood event. This methodology produced a spatially detailed, cloud-reduced composite suitable for flood mapping and hydrological analysis.


 Step 1: Data Preparation:
  - Multi-data acquisition (18, 21 and 23 January 2022) to capture flood inundation
  - in addition to standard Sentinel-2 surface reflectance imagery, a super-resolution (1 m) harmonised Sentinel-2 products to improve spatial details
 Step 2: Cloud and cloud-shadow detection
  - Cloud and cloud-shadow detction was performed n native Sentinel-2 Surface reflectance
  - SCL - scene classification layer was used to identify and mask
    - clouds (medium and high probability)
    - Cirrus clouds
    - Cloud shadows
  - This step produced a binary clear-sky mask, where pixels unaffected by clouds or shadows were retained
 Step 3: Transfer of cloud-shadow mask to super-resolution imagery
  - Cloud shadow mask derived from native Sentinel-2 was applied directly to the correspnding super resolution imagery
  - No projection or resampling was foreced; Earth Engine handled alignement automatically
  - This ensures
    - High-resolution spatial details was preserved
    - Cloud and shadow contamination was removed consistently
  - Super-resolution imagery was treated as a radiometric enhancement, not QA source
 Step 4: Temporal gap-filling with prority ordering
  - Remanining masked pixels in the 18 Jan 2022, imagery were filled using less cloud observation from 21 and 23 January
  - Gap filling was performed using a priority-based unmasking approach, ensuring:
    - Primary reliance on the event-date image
    - Minimal temporal smoothing
    - Preservation of flood extent captured closest to the peak event
 Step 5: Flood-relevant masking strategy
  - Cloud masking was applied conservatively to avoid misclassification of
    - Flood water
    - Saturated soil
    - Shadowed water surfaces
  - Water pixels wereinternationally retained, recongising that cloud shadows can spectrally resenble inundation
! Step 6: Final flood mapping output
  - Final output is a cloud-and shadow-reduced, temporal filled, super-resolution Sentinel-2 image
  - This product was used for
    - Flood extent delineation
    - Visual interpretation
    - Integration with hydrological and inundation modelling
 
 
 ->Sentinel-2 SR (with SCL) 
  -> Cloud & Shadow Detection 
   -> Binary clear-sky Mask
    -> Super-Resolution Sentinel-2
     -> Priority Temporal Filling
      -> Final Flood Mapping Image
  
 
