# Test Protocol

 1. Does the front page load?
 1. Does "All Apps" load?
     1. Does sorting work as expected?
 1. Does a category load?
 1. Does a 2.x plugin page load? (e.g. `/apps/psicquicuniversalclient`)
     1. Does plugin downloading work?
     1. Does "Search for posts" work?
     1. Does ratings work?
 1. Does a 3.x app page load? (e.g. `/apps/cluego`)
     1. Do release downloads work?
     1. When a release is downloaded, is it reflected in the stats page?
 1. Does app page editing work?
     1. Icon?
     1. Any link field?
     1. Details editing?
     1. Deleting a 3.0 release?
         1. Does the release still show in the download stats?
         1. Does the release no longer show in the app page?
         1. Does the release no longer show in the backend?
         1. Does depending on the deleted release fail?
         1. Does submitting a jar with the same name and version succeed?
 1. Does search work?
 1. Do app author pages work? (e.g. `/apps/with_author/John%20"Scooter"%20Morris`)
 1. Does the "About" page load?
 1. Does the "Contact Us" page load and work?
 1. Does the `/backend/all_apps` page work?
     1. Does it refer accurately to icon and release URLs?
 1. Do the admin pages load?

## App Submission Test Protocol

App submissions will principally test the manifest file. The following snippets are for jars created with the manifest files listed below.

To create an empty jar with just a given manifest, first make sure to have an empty file in the current directory. This is because `jar` requires at least one input file (besides the manifest) to create a jar. Run this command to create the jar:

```
jar cmf manifest jar-name.jar empty
```

### Empty manifest test

This should fail: no `Cytoscape-App-Name` in the manifest.

### Simple app test: no version

This should fail: no `Cytoscape-App-Version` in the manifest.

Manifest:

```
Cytoscape-App-Name: blah
```

### Simple app test: no API compatibility

This should fail: no `Cytoscape-API-Compatibility` in the manifest.

Manifest:

```
Cytoscape-App-Name: blah
Cytoscape-App-Version: 1.0
```

### Simple app test: new app

 * This should succeed and require adding a new app page.
 * After submission, the admin should receive an email about the submission. It should be listed in the Pending Apps page.
 * Go back to the "Confirmation" page, then click "No, cancel it". It should no longer be listed in Pending Apps.
 * Resubmit the app, and accept it. It should successfully create an app page.
 * An email from the account in `conf/emails.py/EMAIL_ADDR` should have been sent to the app author confirming the app.
 * The new app page must have the submitter's email address listed as an editor.

Manifest:

```
Cytoscape-App-Name: blah
Cytoscape-App-Version: 1.0
Cytoscape-API-Compatibility: 3.0
```

### Simple app test: new release

This should succeed and not require admin approval. It should still send an email to the admin about the submission.

Manifest:

```
Cytoscape-App-Name: blah
Cytoscape-App-Version: 2.0
Cytoscape-API-Compatibility: 3.0
```

### Simple app test: no authorization

Submit the jar with the same manifest as above but under a different, non-admin account. Submission should be rejected.

### OSGi bundle: no name

This should fail: no `Bundle-Name`.

Manifest:

```
Bundle-SymbolicName: blah
```

### OSGi bundle: no version

This should fail: no `Bundle-Version`.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
```

### OSGi bundle: no Cytoscape imports

This should fail: no Cytoscape packages in `Import-Package`.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 3.0
Import-Package: xyz,abc
```

### OSGi bundle: no Cytoscape version in imports

This should fail: no Cytoscape packages in `Import-Package`.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 3.0
Import-Package: org.cytoscape.a, org.cytoscape.b
```

### OSGi bundle: new release

This should succeed.

 - The minimum Cytoscape version __must__ be `3.5`.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 3.0
Import-Package: org.cytoscape.a;version="(3.0,4]",
  org.cytoscape.b;version="(3.5,4]"
```

### OSGi bundle: export package

This should succeed and ask for a pom and Javadocs.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 4.0
Import-Package: org.cytoscape.a;version="(3.0,4]",
  org.cytoscape.b;version="(3.5,4]"
Export-Package: blah
```

### OSGi bundle: deleted dependency

Delete an existing release. Then try to submit an app that depends on it. This should fail.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 3.0
Import-Package: org.cytoscape.a;version="(3.0,4]",
  org.cytoscape.b;version="(3.5,4]"
Cytoscape-App-Dependencies: GeneMANIA;3.0.0.beta1
```

### OSGi bundle: multiple dependencies

Submission should succeed. After submission, GeneMANIA and ClueGO must list blah as a dependency.

Manifest:

```
Bundle-SymbolicName: blah
Bundle-Name: blah
Bundle-Version: 5.0
Import-Package: org.cytoscape.a;version="(3.0,4]",
  org.cytoscape.b;version="(3.5,4]"
Cytoscape-App-Dependencies: GeneMANIA;3.0.0.beta2, ClueGO;2.0.0
```
