# Common use cases

Use Dossier when someone else needs to review a specific set of files and see what evidence is available, what is missing, and whether the received copy matches the sender's pin.

## Hand off a quality review

A quality technician needs to give a reviewer an inspection export and its supporting files. In **Create bag**, use **Add files**, create the bag, and verify it before publishing a copy. Provide the expected SHA-256 pin separately. The reviewer receives a package with named files and a checklist they can verify independently. [Create and publish a bag](Create-and-Publish)

Try it with the bundled inventory draft and its adjacent CSV. The bag passes integrity and profile checks, matches the original pin, and reports complete requirements. [Getting started](Getting-Started)

## Record a missing inspection result

An operations analyst needs to share the files already collected while a required inspection result is pending. Add the missing requirement and a reason with **Add required gap** before creating the bag. Verification can report that the bag is intact while the checklist remains incomplete. The reviewer can see exactly what to request. [Verification and pins](Verification-and-Pins)

## Verify an evidence package you received

If a colleague sends a Dossier bag, select it in **Review bag**, enter the expected SHA-256 pin you received separately, and choose **Verify**. Read the BagIt, profile, pin, and requirements results separately. If the pin differs, confirm which copy and digest the sender intended. [Verification and pins](Verification-and-Pins)

[Back to the wiki home](Home)
