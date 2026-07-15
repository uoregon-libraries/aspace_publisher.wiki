- case new resource
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user defined string 2 (i.e. empty)
    - ExtractTCData initializes tcmap, sets "boundwith" = "true" in tcmap if bw entry
    -  CheckTCMap uses tc entries' barcodes to try fetching item records
       -  updates tcmap entries 'mms_id' if bw
  - ProcessBib creates new bib
  - ProcessBoundwith updates bwbibs (does NOT create bwbib)
    - if tcmap includes a non-bw tc
      -  ProcessHolding create holding
      -  ProcessItems create items

- case resource update (eg becomes published)
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user def str 2
    - ExtractTCData initializes tcmap, sets "boundwith" = "true" in tcmap if bw entry
    -  CheckTCMap uses tc entries' barcodes to try fetching item records
       - updates tcmap entries 'mms_id' if bw
       - updates tcmap entries 'ils_holding' and 'ils_item' 
  - ProcessBib no change
  - ProcessBoundwith updates bwbibs (i.e. checks for 774)
    - if non-bw tc listed
      - ProcessHolding holding updated
      - ProcessItems items updated

- case new top container-notBoundwith <br>
#essentially a cross between the first 2 cases
  - alma_crup_handler
    -  CheckTCMap uses tc entries' barcodes to try fetching item records
       - tcmap entries will either be set with holding/item ids or left empty
  - ProcessBoundwith
    - will try to set args.HoldingId with non-bw tcmap entry "ils_holding" (may be empty)
  - ProcessHolding
    - create or update holding (depending on args.HoldingId)
  - ProcessItems
    - creates/updates items (depending on tc["ils_item"])

- case new top container-boundwith <br>
#update case, may also run holding/item updates that are unnecessary
  - alma_crup_handler
    - ExtractTCData sets "boundwith" = "true" in tcmap bw entry
    - CheckTCMap sets bwbib's mmsid in tcmap bw entry
  - ProcessBoundwith, updates 774 if needed, continues as in update case

- case top container-notBoundwith removed <br>
#update case, may run updates that are unnecessary
  - ProcessBoundwith
    -   CheckForMissing
        - compares bib's items' barcodes with tcmap entries' barcodes NOT boundwith
        - if the barcode is in alma but not aspace, reports

- case top container-boundwith removed (i.e. no longer appears in tcmap) <br>
#this case cannot be handled by this endpoint. use the boundwith endpoint.