ODIN uses FMs BAPI_ACC_DOCUMENT_POST / BAPI_ACC_DOCUMENT_CHECK for posting, hence SAP standard extension BADI_ACC_DOCUMENT is also available an can be used for instance for authority checks. ODIN comes with the implementation ZODIN_ACC of BADI_ACC_DOCUMENT, which is used for setting the following fields which are not part of the BAPI_ACC_DOCUMENT import interface: BSCHL, REBZG, REBZJ, REBZZ.

Furthermore ODIN provides extensions at various events in Enhancement Spot (se18) ZODIN_EXTENSION. **The filter value in your BAdI implementation must match the field value of STRATEGY in your input data**. Find a list of available extensions below.


| **BAdI Definition / Interface** | **Method** | **Event** | **Recommended Use** | **Effect when Exception zcx_odin is thrown** |
| --- | --- | --- | --- | --- |
| ZODIN_MAPPING /ZODIN_INTF_MAPPING | BEFORE | Before Mapping; called one time per file on test run and live run, see [Batch mode](https://github.com/71tech/ODIN/wiki/Batch-mode) | Manipulate external data before mapping, e.g. translate VAT in % to SAP tax code | Display error message, return to selection screen |
| ZODIN_MAPPING /ZODIN_INTF_MAPPING | AFTER | After Mapping; called one time per file on test run and live run, see [Batch mode](https://github.com/71tech/ODIN/wiki/Batch-mode) | Manipulate internal data after mapping has been done | Display error message, return to selection screen. If you still want to display the ALV list, don't use an exception, but set error state in erroneous line as suggested here: [Snippet after mapping error for ALV list](#snippet-after-mapping-error-for-alv-list) |
| ZODIN_POSTING / ZODIN_INTF_POSTING | BEFORE | Before Call of Function BAPI_ACC_DOCUMENT_POST resp. BAPI_ACC_DOCUMENT_POST; called one time per FI document on test run and live run, see [Batch mode](https://github.com/71tech/ODIN/wiki/Batch-mode) | Check and/or manipulate field values of BAPI structures and tables | Show error message in ALV Grid table for corresponding line items |
| ZODIN_POSTING / ZODIN_INTF_POSTING | AFTER_PRE_COMMIT | After Call of Function BAPI_ACC_DOCUMENT_CHECK resp. BAPI_ACC_DOCUMENT_POST and before potential database commit; called one time per FI document on test run and live run, see [Batch mode](https://github.com/71tech/ODIN/wiki/Batch-mode) | Perform custom action that doesn't require the FI document written on DB, e.g. connect the input file via archive link | Show error message in ALV Grid table for corresponding line items. Rollback will be performed (in case of live run) |
| ZODIN_POSTING / ZODIN_INTF_POSTING | AFTER_POST_COMMIT | After Call of Function BAPI_ACC_DOCUMENT_POST and after database commit; called one time per FI document on live run only, see [Batch mode](https://github.com/71tech/ODIN/wiki/Batch-mode) | Perform custom action that needs to happen after writing on DB is completed, i.e. SELECT from bkpf, bseg, acdoca etc. of new the document can be done | Show error message in ALV Grid table for corresponding line items. Note that booking of FI document has been done and cannot be rolled back |

### Example: before mapping
```
  method ZIF_ODIN_MAPPING~BEFORE.
    "Truncate the first 4 characters of the external invoice no. because
    "it is too long for the XBLNR field,
    "but still unique without the first 4 digits
    FIELD-SYMBOLS <fs> TYPE any.
    READ TABLE external INTO DATA(input_s) INDEX 1.
    DO.
      ASSIGN COMPONENT sy-index OF STRUCTURE input_s TO <fs>.
      IF sy-subrc NE 0.
        EXIT.
      ENDIF.
      IF <fs> = 'XBLNR'.
        DATA(component) = sy-index.
        EXIT.
      ENDIF.
    ENDDO.
    IF component IS NOT INITIAL.
      LOOP AT external INTO input_s.
        IF sy-tabix = 1.
          CONTINUE.
        ENDIF.
        ASSIGN COMPONENT component OF STRUCTURE input_s TO <fs>.
        TRY.
            <fs> = <fs>+4.
            MODIFY external FROM input_s.
          CATCH cx_root.
        ENDTRY.
      ENDLOOP.
    ENDIF.
  endmethod.
```
### Example: after mapping
```
  METHOD zif_odin_mapping~after.
    "Check invoice number (xblnr) is unique in file
    DATA(internal_tmp) = internal.
    DATA internal_s_tmp LIKE LINE OF internal.
    DELETE ADJACENT DUPLICATES FROM internal_tmp COMPARING counter.
    SORT internal_tmp BY xblnr.
    DATA(lines_before) = lines( internal_tmp ).
    DELETE ADJACENT DUPLICATES FROM internal_tmp COMPARING xblnr.
    DATA(lines_after) = lines( internal_tmp ).
    IF lines_before NE lines_after.
      RAISE EXCEPTION TYPE zcx_odin EXPORTING text = 'xblnr (Invoice Number) must be unique within a file'.
    ENDIF.
  ENDMETHOD.
```
### Snippet after mapping error for ALV list
```
    LOOP AT internal INTO DATA(internal_s).
      "...
      output_s-state = zodin_cl_posting=>state-error.
      output_s-msg = 'Optional error text'.
      MODIFY internal FROM internal_s TRANSPORTING state msg.
    ENDLOOP.
```
### Example: before posting
```
  METHOD zodin_intf_posting~before.
    "Check IBAN of vendor against field CUSTOM1
    DATA iban TYPE iban.
    LOOP AT document INTO DATA(document_s).
      CHECK document_s-lifnr IS NOT INITIAL.
      iban = document_s-custom1.
      CONDENSE iban NO-GAPS.
      SELECT COUNT(*) FROM lfbk
        INNER JOIN tiban ON lfbk~bankl = tiban~bankl AND lfbk~bankn = lfbk~bankn AND lfbk~banks = lfbk~banks
        UP TO 1 ROWS
        WHERE lifnr = @document_s-lifnr
          AND iban = @iban.
      IF sy-subrc NE 0.
        RAISE EXCEPTION TYPE zcx_odin EXPORTING text = |IBAN { iban } could not be found within masterdata of vendor { document_s-lifnr }|.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
```