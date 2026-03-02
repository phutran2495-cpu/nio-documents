<script>
    async function  getCheckedHandler(sectionID) {
        const cbs = Array.from(document.querySelectorAll("#" + sectionID + " input[type=checkbox]"));
        let checkboxesStatus = [];
        cbs.forEach((cur) => {
            let mark = (cur.checked) ? "- [X]" : "- [ ]";
            let text = cur.parentNode.textContent.trim();
            checkboxesStatus.push(`${mark} ${text}`);
            const newDivSection =
                (cur.parentNode.nextElementSibling && cur.parentNode.nextElementSibling.tagName.toLowerCase() == "div")
                || !cur.parentNode.nextElementSibling;
            console.log(cur.parentNode.textContent, newDivSection);
            if (newDivSection) {
                checkboxesStatus.push("\n");
            } else {
                checkboxesStatus.push("\n    ");
            }
        });
        try {
            await navigator.clipboard.writeText(checkboxesStatus.join(""));
            console.log('Copied to clipboard');
            console.log(checkboxesStatus.join(""));
        } catch (err) {
            console.error('Failed to copy: ', err);
        }
    }
</script>

# Checklists

## For QA team

### Bug triage

<div id="checklist_qa_1">
    <div><input type="checkbox">Clear description of the observed and expected behaviour</div>
    <div>
        <span><input type="checkbox">Not a duplicate of another bug, or</span>
        <br>
        <span>&emsp;&emsp;<input type="checkbox">Linked as duplicate to another bug</span>
    </div>
    <div>
        <span><input type="checkbox">Assignee confirmed will start work within a week, or</span>
        <br>
        <span>&emsp;&emsp;<input type="checkbox">I escalated to VP and tagged "escalated"</span>
    </div>
    <div><input type="checkbox">Confirmed the component(s) with assignee or director or VP (in that order).</div>
    <div><input type="checkbox">I labeled bug as "triaged" and pasted the checklist as a comment.</div>
    <br>
    <button onclick="javascript:getCheckedHandler('checklist_qa_1');">Copy to clipboard</button>
</div>
<br>

### Building a Backport Release

<div id="checklist_qa_2">
    <div><input type="checkbox">All backport JIRA tickets contain the developer's assurance of thorough testing</div>
    <div><input type="checkbox">All new stable RPMs are installed on pocket-ath-munp3 and a quick-check was successful</div>
    <div><input type="checkbox">All backported JIRA issues added to the changelog and their JIRA fix version was updated</div>
    <br>
    <button onclick="javascript:getCheckedHandler('checklist_qa_2');">Copy to clipboard</button>
</div>
<br>

## For C developers

### Before you create a LIBNIO Pull Request
<div id="checklist_libnio_1">
  <div><input type="checkbox">LIBNIO passes make check</div>
  <div><input type="checkbox">NCORE, NLIVE, NSTORE, NJOIN, CUBES and analytics-c-tools pass make check</div>
  <div>
    <span><input type="checkbox">No change at all in functionality/API, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">added/adjusted unit tests</span>
  </div>
  <div>
    <span><input type="checkbox">Change is fully testable in offline runs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">tested with a live run on a testbed system</span>
  </div>
  <div>
    <span><input type="checkbox">No possibility of performance or memory usage degradation, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">measured the impact on a testbed system under load</span>
  </div>
  <div>
    <span><input type="checkbox">No change that affects SKUs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">discussed with SKU manager</span>
  </div>
  <div>
    <span><input type="checkbox">No manual intervention required during upgrade, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated Ops Upgrade Checklist in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">No public headers modified, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">bumped soname, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">nothing uses the public API I changed</span>
  </div>
  <div>
    <span><input type="checkbox">Not a single line of code from open source was added, and no new third-party library was linked, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">approved by Andreas</span>
  </div>
  <div>
    <span><input type="checkbox">No new components, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated code inventory</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_libnio_1');">Copy to clipboard</button>
</div>
<br>

### When you merge a LIBNIO Pull Request
<div id="checklist_libnio_2">
    <div><input type="checkbox">Built libnio RPM</div>
    <div>
    <span><input type="checkbox">No public headers modified, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">built nio-ncore, nio-nlive, nio-cubes, nio-nstore, nio-analytics-c-tools and nio-njoin RPMs</span>
    </div>
    <br>
    <button onclick="javascript:getCheckedHandler('checklist_libnio_2');">Copy to clipboard</button>
</div>
<br>

### Before you create an NCORE Pull Request
<div id="checklist_ncore_1">
  <div><input type="checkbox">Passes make check</div>
  <div>
    <span><input type="checkbox">No headers changed or headers already in Doxyfile with defgroup and visible in generated results, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Added header to Doxyfile, defined a defgroup, and checked the generated results</span>
  </div>
  <div>
    <span><input type="checkbox">No change in ncore.conf, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Documented options in ncore.conf, and</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Updated NCORE Configuration store in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">No change at all in functionality/API, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">added/adjusted functional tests and/or unit tests</span>
  </div>
  <div>
    <span><input type="checkbox">Change is fully testable in offline runs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">tested with a live run on a testbed system</span>
  </div>
  <div>
    <span><input type="checkbox">No possibility of performance or memory usage degradation, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">measured the impact on a testbed system under load</span>
  </div>
  <div>
    <span><input type="checkbox">No change in logs or schemas, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">followed the FAQ entry on How to update a schema, and updated Confluence for logs and fields, and</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">NLIVE passes make check</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">NJOIN passes make check</span>
  </div>
  <div>
    <span><input type="checkbox">No change in KPIs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Katsamakas confirmed no change, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Nikolas approved the change</span>
  </div>
  <div>
    <span><input type="checkbox">No change that affects SKUs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">discussed with SKU manager</span>
  </div>
  <div>
    <span><input type="checkbox">No manual intervention required during upgrade, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated Ops Upgrade Checklist in Confluence, and/or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated nodemap page in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">No public headers modified, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">bumped soname, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">nothing uses the public API I changed</span>
  </div>
  <div>
    <span><input type="checkbox">Not a single line of code from open source was added, and no new third-party library was linked, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">approved by Andreas</span>
  </div>
  <div>
    <span><input type="checkbox">No new components, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated code inventory</span>
  </div>
  <div>
    <span><input type="checkbox">Standalone changes, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">marked as draft and pointed to prerequisite changes</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_ncore_1');">Copy to clipboard</button>
</div>
<br>

### When you merge an NCORE Pull Request
<div id="checklist_ncore_2">
  <div><input type="checkbox">Built nio-ncore RPM</div>
  <div>
    <span><input type="checkbox">No public headers modified, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">built nio-nlive, nio-analytics-c-tools and nio-njoin RPMs</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_ncore_2');">Copy to clipboard</button>
</div>
<br>

### Before you create an NSTORE Pull Request
<div id="checklist_nstore_1">
  <div><input type="checkbox">Passes make check</div>
  <div>
    <span><input type="checkbox">No change at all in client exit codes, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">discussed with the API team</span>
  </div>
  <div>
    <span><input type="checkbox">No change at all in functionality/API, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">added/adjusted functional tests and/or unit tests</span>
  </div>
  <div>
    <span><input type="checkbox">No possibility of performance or memory usage degradation, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">measured the impact on a testbed system under load</span>
  </div>
  <div>
    <span><input type="checkbox">No change that affects SKUs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">discussed with SKU manager</span>
  </div>
  <div>
    <span><input type="checkbox">No manual intervention required during upgrade, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated Ops Upgrade Checklist in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">Not a single line of code from open source was added, and no new third-party library was linked, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">approved by Andreas</span>
  </div>
  <div>
    <span><input type="checkbox">No new components, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated code inventory</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_nstore_1');">Copy to clipboard</button>
</div>
<br>

### When you create a CUBES Pull Request
<div id="checklist_cubes_1">
  <div><input type="checkbox">Passes make check</div>
  <div>
    <span><input type="checkbox">No possibility of degradation, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">measured performance/memory impact</span>
  </div>
  <div>
    <span><input type="checkbox">No change in functionality/configuration, or else all of the below:</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Added/updated tests under tests directory in nio-cubes repo</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Created a PR for cubes documentation in nio-doc repo</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">Notified users (analytics, custom feeds) about the change</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_cubes_1');">Copy to clipboard</button>
</div>
<br>

### What to look for when reviewing a component
<div id="checklist_components">
  <div><input type="checkbox">Does not use global variables</div>
  <div><input type="checkbox">Its interface is well decoupled</div>
  <div><input type="checkbox">Has unit tests with good coverage</div>
  <div><input type="checkbox">Employs as much information hiding as possible</div>
  <div><input type="checkbox">Requires one header include for using it</div>
  <div><input type="checkbox">Header files follow the source file naming</div>
  <div><input type="checkbox">Has detailed doxygen in public header files</div>
  <div><input type="checkbox">Doxygen includes at least a paragraph describing the component</div>
  <div><input type="checkbox">Copyright notice uses the up-to-date format</div>
  <div><input type="checkbox">Includes a license identifier for any third-party code</div>
  <div><input type="checkbox">Public functions and typedefs use the public prefix</div>
  <div><input type="checkbox">Private functions drop the public prefix</div>
  <div><input type="checkbox">Compilation-unit-internal functions are static</div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_components');">Copy to clipboard</button>
</div>
<br>


## For Analytics (ETL) and API developers
### Before you create an Analytics (ETL) Pull Request
<div id="checklist_analytics_1">
  <div><input type="checkbox">Passes rbuild check</div>
  <div>
    <span><input type="checkbox">Change is fully testable with rbuild, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">tested with a live run on a testbed system</span>
  </div>
  <div>
    <span><input type="checkbox">No manual intervention required during upgrade, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated Ops Upgrade Checklist in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">No migration needed during production update, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">includes tested production update migration</span>
  </div>
  <div>
    <span><input type="checkbox">No possibility of performance or memory usage degradation, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">measured the impact on a testbed system under load</span>
  </div>
  <div>
    <span><input type="checkbox">Not a line of open source was added, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">addition of open source code approved by Ventouras</span>
  </div>
  <div>
    <span><input type="checkbox">Not any new dependency (Requires or BuildRequires) was added, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">addition of new dependency approved by Ventouras</span>
  </div>
  <div>
    <span><input type="checkbox">No change at all in functionality/API, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">added/adjusted functional tests and/or unit tests</span>
  </div>
  <div>
    <span><input type="checkbox">No new components, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated component inventory</span>
  </div>
  <div>
    <span><input type="checkbox">No change in cubes output schemas, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated downstream scripts and checked consumers</span>
  </div>
  <div>
    <span><input type="checkbox">No change in cubes cardinalities, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">considered and/or measured the impact under load</span>
  </div>
  <div>
    <span><input type="checkbox">No change in public interfaces that span 2 releases (e.g. SCV), or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">handled backwards compatibility between current and previous release</span>
  </div>
  <div>
    <span><input type="checkbox">No new pipeline or pipeline change, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">new pipeline or pipeline change has been documented</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_analytics_1');">Copy to clipboard</button>
</div>
<br>


### Before you create an Nio-Python-Libs Pull Request
<div id="checklist_niopythonlibs_1">
  <div><input type="checkbox">Passes rbuild check</div>
  <div>
    <span><input type="checkbox">No manual intervention required during upgrade, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated Ops Upgrade Checklist in Confluence</span>
  </div>
  <div>
    <span><input type="checkbox">No migration needed during production update, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">includes tested production update migration</span>
  </div>
  <div>
    <span><input type="checkbox">Not a line of open source was added, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">addition of open source code approved by Ventouras</span>
  </div>
  <div>
    <span><input type="checkbox">Not any new dependency (Requires or BuildRequires) was added, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">addition of new dependency approved by Ventouras</span>
  </div>
  <div>
    <span><input type="checkbox">No change at all in functionality/API, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">added/adjusted functional tests and/or unit tests</span>
  </div>
  <div>
    <span><input type="checkbox">No new components, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated component inventory</span>
  </div>
  <div>
    <span><input type="checkbox">No change in public APIs, or</span>
    <br>
    <span>&emsp;&emsp;<input type="checkbox">updated API consumers in all repos</span>
  </div>
  <br>
  <button onclick="javascript:getCheckedHandler('checklist_niopythonlibs_1');">Copy to clipboard</button>
</div>
<br>
