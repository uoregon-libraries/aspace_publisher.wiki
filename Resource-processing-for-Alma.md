- case new resource
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user defined string 2 (i.e. empty)
  - ProcessBib creates new bib
  - ProcessBoundwith updates bwbibs (does NOT create bwbib)
    - if tcmap includes a non-bw tc
      -  ProcessHolding create holding
      -  ProcessItems create items

- case resource update (eg becomes published)
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user def str 2
  - ProcessBib no change
  - ProcessBoundwith updates bwbibs (i.e. checks for 774)
    - if non-bw tc listed
      - ProcessHolding holding updated
      - ProcessItems items updated

- case new top container-notBoundwith <br>
#essentially a cross between the first 2 cases
  - alma_crup_handler
    -  CheckTCMap uses tc entries' barcodes to try fetching item records
       -  updates tcmap entries "ils_holding" and "ils_item" using item record if possible
  - ProcessBoundwith
    - will try to set args.HoldingId with non-bw tcmap entry "ils_holding" (may be empty)
  - ProcessHolding
    - create or update holding (depending on args.HoldingId)
  - ProcessItems
    - creates/updates items (depending on tc["ils_item"])

- case new top container-boundwith <br>
#update case, may also attempt holding/item updates that are unnecessary
  - alma_crup_handler
    - ExtractTCData sets "boundwith" = "true" in tcmap bw entry
    - CheckTCMap sets bwbib's mmsid in tcmap bw entry
  - ProcessBoundwith, updates 774 if needed

- case top container-notBoundwith removed <br>
#update case, will attempt updates that may be unnecessary
  - ProcessBoundwith
    -   CheckForMissing
        - compares bib item barcodes with tc list entries NOT boundwith
        - if the barcode is in alma but not aspace, reports

- case top container-boundwith removed (i.e. no longer appears in list of tc) <br>
#this case cannot be handled by this endpoint. use the boundwith endpoint.