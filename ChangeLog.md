# Change Log
All notable changes to this project will be documented in this file.

### Unreleased

## Release 2.8
- FIX : Lead list - SQL injection through the filters, margin columns need the margin right, extra field columns follow their permission - *22/12/2026* - 2.8.3
- FIX : COMPATV25 - Dolibarr 25 and PHP 8.5 compatibility: list columns can be moved from Dolibarr 25, picture of the global search and exports, dates of the numbering - *22/12/2026* - 2.8.3
 + On upgrade: PHP 7.1 is now the minimum version, needed by the TechATM class shared by the ATM modules
- FIX : Compat V24 - CSRF token added on state-changing GET action links (setmod, delete extrafield, unlink, swapstatut, deletecontact) for MAIN_SECURITY_CSRF_WITH_TOKEN=3 - **30/06/2026** - 2.8.2
- FIX : Compat V24 - **30/06/2026** - 2.8.1
- NEW : Compat V23 - **01/04/2026** - 2.8

## Release 2.7
- FIX : Compat V23 - **19/01/2026** - 2.7.1
- NEW : Compat V22, change dolibarr compatibility range : 17.0 -> 22.0 - **08/08/2025** - 2.7.0

## Release 2.6

- FIX : when you check a a object to confirm win or loss, this redirects to a lead with the id of propal selected - *15/04/2025* - 2.6.6
- FIX : fatal when you to confirm win or loss without checking checkbox - *01/04/2025* - 2.6.5
- FIX : fatal loading widget on welcome page - *03/03/2025* - 2.6.4
- FIX : files size logo - *20/02/2025* - 2.6.3
- FIX : Compat v21 - *11/12/2024* - 2.6.2
- FIX : Refonte onglet Affaires DA025406 - *29/08/2024* - 2.6.1
- NEW : Compat v20 - *19/07/2024* - 2.6.0

## Release 2.5

- NEW : TechATM + PAge About + logo - *17/01/2024* - 2.5.0
- NEW : Compat v19 - *12/12/2023* - 2.4.0
  Change dolibarr compatibility 15 min  - 19 max

## Release 2.3


- FIX : remove warning array in action file  - *25/03/2024* - 2.3.21

- FIX : change parameters order for implode function (deprecated since PHP 7.4) - *08/11/2023* - 2.3.20
- FIX : protected field to public field in lead.class - *19/05/2023* - 2.3.19
- FIX : Fix box display with access control - *05/06/2023* - 2.3.18
- FIX : Compat v17 - *04/04/2023* - 2.3.17
- FIX : Fix missing list total - *03/04/2023* -2.3.16
- FIX : Fix bad display of lead in opportunity block - *03/04/2023* - 2.3.15
- FIX : Compat v15 - *16/02/2023* - 2.3.14
- FIX : Compatibility PHP 8.1 - *02/08/2022* - 2.3.13
- FIX : Compatibility V16 - *14/06/2022* - 2.3.12
  - remove db_prefix in dictionnary definitions
  - add token to index
  - add token to list search form
  - add token to url and list sortfield
  - fix fatal : createfromclone does not work...
  - fix module family
- FIX : Multi Module Hook compatibility - *06/05/2022* - 2.3.11
- FIX : Compat V15 : newToken() - *20/04/2022* - 2.3.10
- FIX : change status invoice in lead card *2022-02-22* - 2.3.9
- FIX : Liaison automatique  d'une facture  à une affaire si la propale d'origine est liée à cette affaire.   - *2022-02-22* - 2.3.8
- FIX : Compat V13 : newToken() et $user->socid - *2021-01-11* - 2.3.7
- FIX : Compat V15 - *2021-12-21* - 2.3.6
- FIX : GETPOST (external fix by user @l00ptr) - *2021-12-06* - 2.3.5
- FIX : function name is now closeProposal() and not cloture(), then we use mthod_exists - *2021-10-28* - 2.3.4
- FIX : Compatibility with Dolibarr v14 (removal of `total` fields from
        the invoice table and the proposal table) - *2021-10-07* - 2.3.3
- FIX : List compatibility with Dolibarr v14 (empty value for sales
        person selector is now -1) - *2021-09-09* - 2.3.2
- FIX : Box compatibility for Dolibarr V13 - *2021-yy-mm* - 2.3.1
- NEW : Add tab count badges for tabs "Contacts", "Files" and "Notes"


---
## Old Changelog

***** ChangeLog for 2.2 compared to 2.1.7 *****
FIX : delete "setPrecisionY" function

***** ChangeLog for 2.0 compared to 1.16 *****
NEW : Better management of close or open leads

***** ChangeLog for 1.16 compared to 1.15 *****
NEW : Only for 5.0 with good list management
NEW : Can create contract from lead

***** ChangeLog for 1.15 compared to 1.14 *****
FIX : error into log on addSearchEntry hook

***** ChangeLog for 1.14 compared to 1.12 *****
FIX : Lead visibility according user right on thirdparties
NEW : Can create propal on Lead page
NEW : Can clone propal on Lead page

***** ChangeLog for 1.12 compared to 1.11 *****
NEW : Add developer feature to manage template
NEW : Add quick search on Lead Ref

***** ChangeLog for 1.11 compared to 1.10 *****
NEW : Add feature to create event linked to lead

***** ChangeLog for 1.10 compared to 1.9 *****
NEW : Add more information into lead box under contract/propal/etc...
NEW : Add export on Propal not linked to Lead

***** ChangeLog for 1.9 compared to 1.8 *****
FIX : Add option to link multiple lead on contract (from contract card)

***** ChangeLog for 1.8 compared to 1.7 *****
NEW : Add setting to disabeld thirdparty mandatory field
NEW : Add option to link multiple lead on contract
FIX : Shouldn't propose disabled users #13

***** ChangeLog for 1.7 compared to 1.6 *****
FIX : Fix problem with Dolibarr 3.8

***** ChangeLog for 1.5.1 compared to 1.5 *****
NEW : Italian language

***** ChangeLog for 1.5 compared to 1.3 *****
FIX : Problem on extrafields creation
NEW : Merge from GPC solution repository code review

***** ChangeLog for 1.3 compared to 1.2 *****
FIX : problem on tab File attached

***** ChangeLog for 1.2 compared to 1.1 *****
NEW : Can link to lead directly from proposal/order/invoice/contract
NEW : close lead (status lost) will update all proposal to status not signed
NEW : Some graph and data
NEW : New tabs notes and attached documents
NEW : Add list lead into cutomer tabs (thridparty module)
NEW : Add lead export into export module
