<!---
Deze readme.md wordt gebruikt om het gedicht via GIThub Pages te ontsluiten als https://sinterklaasgedicht.github.io/repo_name/
-->

{% capture my_include %}{% include_relative gedicht.md %}{% endcapture %}
{{ my_include | markdownify }}
