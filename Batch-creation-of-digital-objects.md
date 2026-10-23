The digital object workflow was set up to provide a way to batch create digital objects in ArchivesSpace with json files exported from Oregon Digital. One quirk is that the incoming json uses "x" as a placeholder for the repository id in the uri value in "linked_instances", and the workflow replaces it with the actual value (there is only one repository currently).

The json file is essentially {"digital_objects":[]}
with the contents of the array a series of json objects for importing into ArchivesSpace.
For details on what is in the digital object representation, see https://archivesspace.github.io/archivesspace/api/#create-a-digital-object.

To use the workflow:
log into ArchivesSpace by providing your credentials at /as/login.html
then submit your json file at /as/do.html

The system will return aspace's responses to creating the digital objects and updating the archival object or resource (i.e. making the digital object an instance of the archival object or resource).
