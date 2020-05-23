## Summary
Every 12 months, the SSL certs for Blockparty will need to be renewed. This document contains the steps required for regenerating the certifications. 

## About
* the SSL certs have been purchased through Commodore: https://comodosslstore.com/
* they are configured and applied using AWS Certification Manager

## Steps for renewal (OUTDATED NOW THAT WE ARE USING AWS GENERATED SSL CERT)
* Purchase renewal on Commodore's website
* Once the purchase is complete, click "Generate Cert Now"
* Follow the instructions (here)[https://www.entrustdatacard.com/knowledgebase/how-to-generate-certificate-signing-request-using-microsoft-management-console-mmc-on-windows-2012] to generate a new CSR
* Import new cert using Certification Manager