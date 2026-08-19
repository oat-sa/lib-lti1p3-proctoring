CHANGELOG
=========

0.5.0
-----

* Added optional `custom` payload to ACS control model, factory and serialization
* **Breaking change:** `AcsControlInterface` requires `getCustom()` and `setCustom()` — update concrete implementations before bumping

0.4.0
-----

* Added EndAssessment launch message builder
* Updated StartAssessment launch message builder for end_assessment_return claim handling
* Updated documentation

0.3.0
-----

* Added method to the AcsServiceClient to work with claim
* Updated documentation

0.2.0
-----

* Added github actions CI
* Removed jenkins and travis CI
* Updated oat-sa/lib-lti1p3-core dependency to version 6.0
* Updated documentation

0.1.0
-----

* Added StartProctoring and StartAssessment launch message builders
* Added ACS control and control result models, factories and serializers  
* Added ACS service client
* Added ACS service server request handler and related control processor interface
* Added psalm support
* Added documentation

