Sessions are the core of PDS single sign-on.
A session contains user attributes from the logged in user's identities.

## Session Duration
A session lasts ??????

## Session XML
A session's user attributes can be accessed via the PDS XML API via URLS of the form

    https://login.library.nyu.edu?func=get-attribute&attribute=bor_info&pds_handle=1272013164446375231085193698475

Sample session XML, served as `Content-Type:text/xml; charset=UTF-8`

    <?xml version="1.0" encoding="UTF-8"?>
    <bor-info>
      <id>N12345678</id>
      <exl_id>N12345678</exl_id>
      <nyuidn>N12345678</nyuidn>
      <barcode>01234567891011</barcode>
      <bor-status>01</bor-status>
      <bor-type></bor-type>
      <expiry-date>20121031</expiry-date>
      <name>First Middle</name>
      <uid>netid01</uid>
      <email>netid01@nyu.edu</email>
      <email_address>netid01@nyu.edu</email_address>
      <institute>NYU</institute>
      <cn>First Middle Surname</cn>
      <givenname>First Middle</givenname>
      <sn>Surname</sn>
      <verification>vErIfIcAtIoN</verification>
      <opensso>true</opensso>
      <nyu_shibboleth>true</nyu_shibboleth>
      <entitlements>
        urn:mace:nyu.edu:entl:its:wikispriv;urn:mace:nyu.edu:entl:its:classes;urn:mace:nyu.edu:entl:its:qualtrics;urn:mace:nyu.edu:entl:lib:eresources;urn:mace:nyu.edu:entl:its:wikispub;urn:mace:nyu.edu:entl:its:webspace;urn:mace:nyu.edu:entl:lib:ideaexchange;urn:mace:nyu.edu:entl:its:projmgmt;urn:mace:nyu.edu:entl:its:files;urn:mace:incommon:entitlement:common:1
      </entitlements>
      <edupersonentitlement>
        <value>urn:mace:nyu.edu:entl:its:wikispriv</value>
        <value>urn:mace:nyu.edu:entl:its:classes</value>
        <value>urn:mace:nyu.edu:entl:its:qualtrics</value>
        <value>urn:mace:nyu.edu:entl:lib:eresources</value>
        <value>urn:mace:nyu.edu:entl:its:wikispub</value>
        <value>urn:mace:nyu.edu:entl:its:webspace</value>
        <value>urn:mace:nyu.edu:entl:lib:ideaexchange</value>
        <value>urn:mace:nyu.edu:entl:its:projmgmt</value>
        <value>urn:mace:nyu.edu:entl:its:files</value>
        <value>urn:mace:incommon:entitlement:common:1</value>
      </edupersonentitlement>
      <ill-permission>Y</ill-permission>
      <college_code>GA</college_code>
      <college_name>Graduate School of Arts and Science</college_name>
      <dept_code>CSCI</dept_code>
      <dept_name>DIVISION OF LIBRARIES</dept_name>
      <major_code>GAINMSCE</major_code>
      <major>Compter Science</major>
    </bor-info>

__Note__: id will always be "N" number

Sample error XML, seved as `Content-Type:text/html; charset=UTF-8` (Ain't PDS grand!)

    <?xml version="1.0" encoding="UTF-8" ?>
    <pds>
      <error>Error User does not exist</error>
    </pds>

## Exposing Attributes in the Session XML
If you're not seeing a desired attribute in the XML, you might have to add a
[mapping to the attribute](/NYULibraries/pds/blob/master/program/conf/bor_info.tags).
This is just how PDS works.
