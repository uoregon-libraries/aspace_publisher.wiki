- case new resource
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user defined string 2 (i.e. empty)
  - ProcessBib creates new bib
  - ProcessBoundwith updates bwbib (does NOT create bwbib)
    - if tcmap includes a non-bw tc
      -  ProcessHolding
      -  ProcessItems

- case resource update (eg becomes published)
  - alma_crup_handler 
    - getMmsId sets args.MmsId = user def str 2
  - ProcessBib no change
  - ProcessBoundwith bwbib updated (i.e. checks for 774)
    - if non-bw tc listed
      - ProcessHolding holding updated
      - ProcessItems items updated

- case new top container-notBoundwith <br>
#essentially a cross between the first 2 cases
  - alma_crup_handler
    -  CheckTCMap uses tc barcode to try fetching item
       -  updates tcmap entries with holding and item ids if possible
  - ProcessBoundwith
    - will set args.HoldingId if ANY tcmap entry with a holding id
  - ProcessHolding
    - will attempt to update holding
  - ProcessItems
    - creates new item

- case new top container-boundwith <br>
#update case, will attempt updates that may be unnecessary
  - alma_crup_handler
    - ExtractTCData sets boundwith true in tcmap entry
    - CheckTCMap sets mmsid for bwbib in tcmap entry
  - ProcessBoundwith, updates 774 if needed

- case top container-notBoundwith removed <br>
#update case, will attempt updates that may be unnecessary
  - ProcessBoundwith
    -   CheckForMissing
        - compares bib item barcodes with tc list entries NOT boundwith
        - if the barcode is in alma but not aspace, reports

- case top container-boundwith removed (i.e. no longer appears in list of tc) <br>
#this case cannot be handled by this endpoint. use the boundwith endpoint.