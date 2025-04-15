<html>
<body>
<!--StartFragment--><html><head></head><body><h2>📁 Module Search Tool</h2>
<p>This page documents the <strong>Module Search Across Characterizations</strong> module, a key part of the <strong>PVMCF Data Explorer</strong> Shiny for Python application.</p>
<hr>
<h3>🔎 Overview</h3>
<p>The Module Search tool allows users to search across PV characterization datasets by either <code inline="">module-id</code> or <code inline="">serial-number</code>. It streamlines the process of retrieving multiple measurement types and downloading clean, organized CSV files in a single ZIP export.</p>
<hr>
<h3>🚀 Features</h3>
<ul>
<li>
<p><strong>Search by ID or Serial</strong>: Lookup modules by ID(s) or serial numbers (comma-separated).</p>
</li>
<li>
<p><strong>Tabbed Views</strong>: Quickly review IV, DIV, EL, IR, UVF, scanner, and status data in one interface.</p>
</li>
<li>
<p><strong>One-Click Downloads</strong>: Export all related data and a summary README as a ZIP archive.</p>
</li>
<li>
<p><strong>Dynamic Tables</strong>: Outputs update automatically based on your search input.</p>
</li>
</ul>
<hr>
<h3>🤪 Screenshot Gallery</h3>
<p>Add screenshots by placing them in the <code inline="">/images/</code> folder in your repo and referencing them like this:</p>
<pre><code class="language-markdown">![Search Interface](../images/module_search_ui.png)
</code></pre>
<p>Here’s a sample layout you might use:</p>
<h4>🔍 Search Panel</h4>
<p><img src="https://github.com/user-attachments/assets/8687777c-3cce-4c91-90a0-9eaaadeb4fbd" alt="Search Bar"></p>
<h4>📈 Example Output Table (IV Tab)</h4>
<p><img src="https://chatgpt.com/images/iv_table_preview.png" alt="IV Table"></p>
<h4>📁 CSV Export Summary</h4>
<p><img src="https://chatgpt.com/images/zip_export_summary.png" alt="ZIP Output"></p>
<hr>
<h3>🗃️ Tables Queried</h3>
<p>This module pulls data from the following tables:</p>

Table Name | Description
-- | --
sinton-iv-metadata | IV curve metadata
dark-iv-metadata | Dark IV curve metadata
el-metadata | Electroluminescence imaging
ir-indoor-metadata | Indoor infrared imaging
uvf-indoor-metadata | UV fluorescence metadata
scanner-nc-metadata | 3D scanner data
module-status | Tracking deployment/retirement
module-metadata | Metadata used in README summary


<hr>
<h3>📅 Example ZIP Contents</h3>
<p>A sample ZIP archive includes:</p>
<pre><code>📁 all_results.zip
 ├── iv_results.csv
 ├── darkiv_results.csv
 ├── el_results.csv
 ├── ir_results.csv
 ├── uvf_results.csv
 ├── scanner_results.csv
 ├── status_results.csv
 └── README.txt  &lt;-- summary from module-metadata
</code></pre>
<hr>
<h3>🔗 FAIR Principles Alignment</h3>
<p>This module supports FAIR data practices by:</p>
<ul>
<li>
<p><strong>Findability</strong>: Modules can be searched via unique IDs or serial numbers.</p>
</li>
<li>
<p><strong>Accessibility</strong>: Data and metadata are downloadable in open CSV format.</p>
</li>
<li>
<p><strong>Interoperability</strong>: Measurements are harmonized across multiple tables.</p>
</li>
<li>
<p><strong>Reusability</strong>: A human-readable README describes the exported dataset.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
![image](https://github.com/user-attachments/assets/8687777c-3cce-4c91-90a0-9eaaadeb4fbd)
