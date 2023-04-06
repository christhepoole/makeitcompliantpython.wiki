# Prolog Documentation
The following is some documentation for the file allLicenseFacts.pl and for the prolog console in the app.
## Prolog Facts
| Fact                                                | Definition                                                                                                         |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| can_use_commercially(License)                       | You can use the software licensed under this license commercially                                                  |
| can_distribute(License)                             | You can distribute the software licensed under this license without any additional conditions                      |
| can_modify(License)                                 | You can modify the software licensed under this license without any additional conditions                          |
| can_use_privately(License)                          | You can use the software licensed under this license privately                                                     |
| patent_use(License)                                 | You can use the patent of the software licensed under this license                                                 |
| has_condition(License, Condition)                   | The license has a condition Condition before either distributing or modifying software licensed under this license |
| limitation_patent_use(License)                      | You can't use the patent of the software licensed under this license                                               |
| limitation_liability(License)                       | The license includes a limitation of liablity                                                                      |
| limitation_trademark_use(License)                   | You can't use the trademark of the software licensed under this license                                            |
| limitation_warranty(License)                        | No warranty is provided under this License                                                                         |
| permission(License, Permission)                     | Under the license you have permission Permission                                                                   |
| condition_before_distribution(License, Condition)   | Under the license, before you distribute software licensed under this license, you must adhere to this condition   |
| condition_before_modification(License, Condition)   | Under the license, before you modify software licensed under this license, you must adhere to this condition       |
| limitation(License, Limitation)                     | Under the license there is a limitation Limitation                                                                 |
| license_a(License)                                  | The license you uploaded first                                                                                     |
| license_b(License)                                  | The license you uploaded second                                                                                    |
| license_a_permission(Permission)                    | Under license_a you have permission Permission                                                                     |
| license_b_permission(Permission)                    | Under license_b you have permission Permission                                                                     |
| license_a_condition(Condition)                      | license_a has a condition Condition before either distributing or modifying software licensed under this license   |
| license_b_condition(Condition)                      | license_b has a condition Condition before either distributing or modifying software licensed under this license   |
| license_a_conditions_before_distribution(Condition) | Under license_a, before you distribute software licensed under this license, you must adhere to this condition     |
| license_b_conditions_before_distribution(Condition) | Under license_b, before you distribute software licensed under this license, you must adhere to this condition     |
| license_a_conditions_before_modification(Condition) | Under license_a, before you modify software licensed under this license, you must adhere to this condition         |
| license_b_conditions_before_modification(Condition) | Under license_b, before you modify software licensed under this license, you must adhere to this condition         |
| license_a_limitation(Limitation)                    | Under license_a there is a limitation Limitation                                                                   |
| license_b_limitation(Limitation)                    | Under license_b there is a limitation Limitation                                                                   |

## Licenses Available
| License                                                    |
|------------------------------------------------------------|
| BSD Zero Clause License                                    |
| Academic Free License v3.0                                 |
| GNU Affero General Public License v3.0                     |
| Apache License 2.0                                         |
| Artistic License 2.0                                       |
| BSD 2-Clause Simplified License                            |
| BSD 3-Clause Clear License                                 |
| BSD 3-Clause New or Revised License                        |
| BSD 4-Clause Original or Old License                       |
| Boost Software License 1.0                                 |
| Creative Commons Attribution 4.0 International             |
| Creative Commons Attribution Share Alike 4.0 International |
| Creative Commons Zero v1.0 Universal                       |
| CeCILL Free Software License Agreement v2.1                |
| CERN Open Hardware License Version 2 - Permissive          |
| CERN Open Hardware License Version 2 - Strongly Reciprocal |
| CERN Open Hardware License Version 2 - Weakly Reciprocal   |
| Educational Community License v2.0                         |
| Eclipse Public License 1.0                                 |
| Eclipse Public License 2.0                                 |
| European Union Public License 1.1                          |
| European Union Public License 1.2                          |
| GNU Free Documentation License v1.3                        |
| GNU General Public License v2.0                            |
| GNU General Public License v3.0                            |
| ISC License                                                |
| GNU Lesser General Public License v2.1                     |
| GNU Lesser General Public License v3.0                     |
| LaTeX Project Public License v1.3c                         |
| MIT No Attribution                                         |
| MIT License                                                |
| Mozilla Public License 2.0                                 |
| Microsoft Public License                                   |
| Microsoft Reciprocal License                               |
| Mulan Permissive Software License, Version 2               |
| University of Illinois-NCSA Open Source License            |
| Open Data Commons Open Database License v1.0               |
| SIL Open Font License 1.1                                  |
| Open Software License 3.0                                  |
| PostgreSQL License                                         |
| The Unlicense                                              |
| Universal Permissive License v1.0                          |
| Vim License                                                |
| Do What The Fck You Want To Public License                 |
| zlib License                                               |


## Permissions
| Permission           | Meaning                                                                                       |
|----------------------|-----------------------------------------------------------------------------------------------|
| can_use_commercially | You can use the software licensed under this license commercially                             |
| can_distribute       | You can distribute the software licensed under this license without any additional conditions |
| can_modify           | You can modify the software licensed under this license without any additional conditions     |
| can_use_privately    | You can use the software licensed under this license privately                                |
| patent_use           | You can use the patent of the software licensed under this license                            |


## Conditions
| Condition                          | Meaning                                                                                                                                                                                                            |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| disclose_source_code               | When distributing the software licensed under this license, you must disclose the source code                                                                                                                      |
| copyright_license_with_source_code | You must include a copy of this license and copyright notice with the source code when distributing software licensed under this license                                                                           |
| copyright_license_with_binaries    | You must include a copy of this license and copyright notice with the binaries when distributing software licensed under this license                                                                              |
| network_use_is_distribution        | Users who interact with the licensed software over a network should be able to obtain a copy of the source code                                                                                                    |
| same_license                       | Any modifications of the licensed code must be distributed under the same license. With some licenses, a similar license is acceptable                                                                             |
| same_license_modded_files          | Any modifications of existing files must be distributed under the same license. With some licenses, a similar license is acceptable                                                                                |
| same_license_library               | Any modifications of the licensed code must be distributed under the same license. With some licenses, a similar license is acceptable, or may not apply for software that uses the licensed software as a library |
| document_changes                   | You must document any changes you make to the licensed software                                                                                                                                                    |

## Limitations
| Limitation    | Meaning                                                                 |
|---------------|-------------------------------------------------------------------------|
| liability     | The license includes a limitation of liability                          |
| l_patent_use  | You can't use the patent of the software licensed under this license    |
| warranty      | No warranty is provided                                                 |
| trademark_use | You can't use the trademark of the software licensed under this license |