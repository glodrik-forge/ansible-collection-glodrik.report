# glodrik\.report Release Notes

**Topics**

- <a href="#v1-0-2">v1\.0\.2</a>
    - <a href="#minor-changes">Minor Changes</a>
    - <a href="#bugfixes">Bugfixes</a>
- <a href="#v1-0-1">v1\.0\.1</a>
    - <a href="#bugfixes-1">Bugfixes</a>
- <a href="#v1-0-0">v1\.0\.0</a>
    - <a href="#major-changes">Major Changes</a>

<a id="v1-0-2"></a>
## v1\.0\.2

<a id="minor-changes"></a>
### Minor Changes

* GitHub now offers issue forms for callback bugs\, feature requests\, questions\, and feedback\.
* The README explains how to report playbook results from an existing Ansible controller into Glodrik\'s job history\.
* The collection has a repository of its own\, github\.com/glodrik\-forge/ansible\-collection\-glodrik\.report\.
* report \- sends its requests with Ansible\'s <code>open\_url</code>\, as collections should\; <code>\~/\.netrc</code> isn\'t used\.

<a id="bugfixes"></a>
### Bugfixes

* report \- the documentation of <code>ca\_file</code> says what it does \- the file is trusted instead of the system\'s CAs\, not besides them\.

<a id="v1-0-1"></a>
## v1\.0\.1

<a id="bugfixes-1"></a>
### Bugfixes

* Stays quiet inside Glodrik\'s own jobs\.
* Works with ansible\-core before and after 2\.19\.

<a id="v1-0-0"></a>
## v1\.0\.0

<a id="major-changes"></a>
### Major Changes

* First version \- reports ansible\-playbook runs to Glodrik\.
