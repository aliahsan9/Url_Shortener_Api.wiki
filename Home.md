Welcome to the Url_Shortener_Api wiki!
<html>
<body>
<!--StartFragment--><h3 data-section-id="10rmw79" data-start="791" data-end="807"><strong data-start="795" data-end="807">Overview</strong></h3>
<p data-start="808" data-end="1043">The Url_Shortener project is a <strong data-start="839" data-end="869">monolithic web application</strong> built with <strong data-start="881" data-end="897">.NET Web API</strong> and <strong data-start="902" data-end="916">SQL Server</strong>. It allows users to generate short URLs from long URLs and redirect users to the original URL when the short URL is visited.</p>
<p data-start="1045" data-end="1068"><strong data-start="1045" data-end="1066">Key Technologies:</strong></p>
<ul data-start="1069" data-end="1172">
<li data-section-id="h3m5hs" data-start="1069" data-end="1090">
<p data-start="1071" data-end="1090">.NET Web API (C#)</p>
</li>
<li data-section-id="miyb6q" data-start="1091" data-end="1129">
<p data-start="1093" data-end="1129">Entity Framework Core (Code First)</p>
</li>
<li data-section-id="1ckmz5v" data-start="1130" data-end="1144">
<p data-start="1132" data-end="1144">SQL Server</p>
</li>
<li data-section-id="153kh71" data-start="1145" data-end="1172">
<p data-start="1147" data-end="1172">Monolithic Architecture</p>
</li>
</ul>
<hr data-start="1174" data-end="1177">
<h3 data-section-id="kylm4h" data-start="1179" data-end="1195"><strong data-start="1183" data-end="1195">Features</strong></h3>
<ol data-start="1196" data-end="1371">
<li data-section-id="ntuxrz" data-start="1196" data-end="1235">
<p data-start="1199" data-end="1235">Generate short URLs from long URLs</p>
</li>
<li data-section-id="m8pwz7" data-start="1236" data-end="1277">
<p data-start="1239" data-end="1277">Redirect short URLs to original URLs</p>
</li>
<li data-section-id="1x0g6ty" data-start="1278" data-end="1316">
<p data-start="1281" data-end="1316">Store URLs in SQL Server database</p>
</li>
<li data-section-id="y41kum" data-start="1317" data-end="1340">
<p data-start="1320" data-end="1340">Track click counts</p>
</li>
<li data-section-id="uud8jq" data-start="1341" data-end="1371">
<p data-start="1344" data-end="1371">Swagger API documentation</p>
</li>
</ol>
<hr data-start="1373" data-end="1376">
<h3 data-section-id="ww4sj7" data-start="1378" data-end="1398"><strong data-start="1382" data-end="1398">Architecture</strong></h3>
<ul data-start="1399" data-end="1658">
<li data-section-id="69xoen" data-start="1399" data-end="1460">
<p data-start="1401" data-end="1460"><strong data-start="1401" data-end="1428">Monolithic Architecture</strong>: All layers in a single project</p>
</li>
<li data-section-id="1ad16wo" data-start="1461" data-end="1658">
<p data-start="1463" data-end="1471">Folders:</p>
<pre class="overflow-visible! px-0!" data-start="1474" data-end="1658"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Controllers/ → Handles API endpoints</span><br><span>Services/    → Business logic</span><br><span>Data/        → Database context</span><br><span>Models/      → Entity models</span><br><span>DTOs/        → Data transfer objects</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
</li>
</ul>
<p data-start="1660" data-end="1669"><strong data-start="1660" data-end="1669">Flow:</strong></p>
<ol data-start="1670" data-end="1887">
<li data-section-id="1yv9jkp" data-start="1670" data-end="1718">
<p data-start="1673" data-end="1718">Client sends a long URL via POST <code data-start="1706" data-end="1716">/api/url</code></p>
</li>
<li data-section-id="108ymhz" data-start="1719" data-end="1783">
<p data-start="1722" data-end="1783"><code data-start="1722" data-end="1737">UrlController</code> calls <code data-start="1744" data-end="1756">UrlService</code> to generate a short code</p>
</li>
<li data-section-id="plspzo" data-start="1784" data-end="1833">
<p data-start="1787" data-end="1833">Short URL is saved in SQL Server via EF Core</p>
</li>
<li data-section-id="st7afa" data-start="1834" data-end="1887">
<p data-start="1837" data-end="1887">GET <code data-start="1841" data-end="1855">/{shortCode}</code> redirects to the original URL</p>
</li>
</ol>
<hr data-start="1889" data-end="1892">
<h3 data-section-id="zjxouq" data-start="1894" data-end="1922"><strong data-start="1898" data-end="1922">Installation / Setup</strong></h3>
<p data-start="1924" data-end="1942"><strong data-start="1924" data-end="1942">Prerequisites:</strong></p>
<ul data-start="1943" data-end="2001">
<li data-section-id="18d0pn2" data-start="1943" data-end="1963">
<p data-start="1945" data-end="1963">Visual Studio 2022</p>
</li>
<li data-section-id="1n2pv3r" data-start="1964" data-end="1981">
<p data-start="1966" data-end="1981">.NET 8 or 7 SDK</p>
</li>
<li data-section-id="1s27vsm" data-start="1982" data-end="2001">
<p data-start="1984" data-end="2001">SQL Server + SSMS</p>
</li>
</ul>
<p data-start="2003" data-end="2013"><strong data-start="2003" data-end="2013">Steps:</strong></p>
<ol data-start="2014" data-end="2546">
<li data-section-id="bizsa5" data-start="2014" data-end="2082">
<p data-start="2017" data-end="2038">Clone the repository:</p>
<pre class="overflow-visible! px-0!" data-start="2042" data-end="2082"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>git clone &lt;repository-url&gt;</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
</li>
<li data-section-id="17s7kql" data-start="2083" data-end="2126">
<p data-start="2086" data-end="2126">Open <code data-start="2091" data-end="2109">UrlShortener.Api</code> in Visual Studio</p>
</li>
<li data-section-id="1eic9f6" data-start="2127" data-end="2339">
<p data-start="2130" data-end="2177">Update connection string in <code data-start="2158" data-end="2176">appsettings.json</code>:</p>
<pre class="overflow-visible! px-0!" data-start="2181" data-end="2339"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼr">"ConnectionStrings"</span><span>: {</span><br><span>  "DefaultConnection": </span><span class="ͼr">"Server=.;Database=UrlShortenerDb;Trusted_Connection=True;TrustServerCertificate=True"</span><br><span>}</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
</li>
<li data-section-id="ts13yk" data-start="2340" data-end="2440">
<p data-start="2343" data-end="2376">Open <strong data-start="2348" data-end="2375">Package Manager Console</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="2380" data-end="2440"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Add-Migration InitialCreate</span><br><span>Update-Database</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
</li>
<li data-section-id="1dyr7om" data-start="2441" data-end="2546">
<p data-start="2444" data-end="2498">Run the project (<code data-start="2461" data-end="2465">F5</code>) and open Swagger for testing:</p>
<pre class="overflow-visible! px-0!" data-start="2502" data-end="2546"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>https://localhost:5001/swagger</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
</li>
</ol>
<hr data-start="2548" data-end="2551">
<h3 data-section-id="py0fm6" data-start="2553" data-end="2574"><strong data-start="2557" data-end="2574">API Endpoints</strong></h3>
<p data-start="2576" data-end="2599"><strong data-start="2576" data-end="2599">1. Create Short URL</strong></p>
<pre class="overflow-visible! px-0!" data-start="2600" data-end="2718"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>POST /api/url</span><br><span>Body: { "url": "https://example.com" }</span><br><span>Response: { "shortUrl": "https://localhost:5001/aX3kP9" }</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2720" data-end="2751"><strong data-start="2720" data-end="2751">2. Redirect to Original URL</strong></p>
<pre class="overflow-visible! px-0!" data-start="2752" data-end="2823"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>GET /{shortCode}</span><br><span>Example: GET /aX3kP9</span><br><span>Redirects to original URL</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2825" data-end="2828">
<h3 data-section-id="18ghtgy" data-start="2830" data-end="2853"><strong data-start="2834" data-end="2853">Database Schema</strong></h3>
<p data-start="2855" data-end="2875"><strong data-start="2855" data-end="2865">Table:</strong> ShortUrls</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Column | Type | Description
-- | -- | --
Id | int | Primary Key
OriginalUrl | nvarchar | Original long URL
ShortCode | nvarchar | Generated short code
CreatedDate | datetime | Creation timestamp
ClickCount | int | Number of times URL clicked

</div></div>
<hr data-start="3291" data-end="3294">
<h3 data-section-id="1p9aaip" data-start="3296" data-end="3340"><strong data-start="3300" data-end="3340">How it Works (Short Code Generation)</strong></h3>
<ul data-start="3341" data-end="3510">
<li data-section-id="haficj" data-start="3341" data-end="3408">
<p data-start="3343" data-end="3408">Uses <strong data-start="3348" data-end="3356">Guid</strong> and substring to generate 6-character short codes</p>
</li>
<li data-section-id="1g4izw3" data-start="3409" data-end="3459">
<p data-start="3411" data-end="3459">Stored in the database along with original URL</p>
</li>
<li data-section-id="18utuk7" data-start="3460" data-end="3510">
<p data-start="3462" data-end="3510">Redirect fetches the original URL by <code data-start="3499" data-end="3510">ShortCode</code></p>
</li>
</ul>
<hr data-start="3512" data-end="3515">
<h3 data-section-id="jxiydh" data-start="3517" data-end="3541"><strong data-start="3521" data-end="3541">Folder Structure</strong></h3>
<pre class="overflow-visible! px-0!" data-start="3542" data-end="3808"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>UrlShortener.Api</span><br><span>│</span><br><span>├── Controllers</span><br><span>│     UrlController.cs</span><br><span>├── Services</span><br><span>│     UrlService.cs</span><br><span>├── Data</span><br><span>│     AppDbContext.cs</span><br><span>├── Models</span><br><span>│     ShortUrl.cs</span><br><span>├── DTOs</span><br><span>│     CreateShortUrlRequest.cs</span><br><span>│     CreateShortUrlResponse.cs</span><br><span>├── Program.cs</span><br><span>├── appsettings.json</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3810" data-end="3813">
<h3 data-section-id="1vsixnc" data-start="3815" data-end="3842"><strong data-start="3819" data-end="3842">Future Improvements</strong></h3>
<ul data-start="3843" data-end="4026">
<li data-section-id="17bfda" data-start="3843" data-end="3886">
<p data-start="3845" data-end="3886">Use <strong data-start="3849" data-end="3859">Base62</strong> encoding for short codes</p>
</li>
<li data-section-id="6r3mpy" data-start="3887" data-end="3904">
<p data-start="3889" data-end="3904">Expiring URLs</p>
</li>
<li data-section-id="q37dxe" data-start="3905" data-end="3941">
<p data-start="3907" data-end="3941">Analytics (IP, country, browser)</p>
</li>
<li data-section-id="mofyxz" data-start="3942" data-end="3985">
<p data-start="3944" data-end="3985">Caching with Redis for high performance</p>
</li>
<li data-section-id="jo51lb" data-start="3986" data-end="4026">
<p data-start="3988" data-end="4026">Rate limiting and anti-spam measures</p>
</li>
</ul>
<hr data-start="4028" data-end="4031">
<h3 data-section-id="h7hsym" data-start="4033" data-end="4051"><strong data-start="4037" data-end="4051">References</strong></h3>
<ul data-start="4052" data-end="4223">
<li data-section-id="1165be9" data-start="4052" data-end="4151">
<p data-start="4054" data-end="4151"><a data-start="4054" data-end="4149" rel="noopener" target="_new" class="decorated-link cursor-pointer">Microsoft Docs - ASP.NET Core Web API<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-il7yfj1b.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-section-id="qtdljv" data-start="4152" data-end="4223">
<p data-start="4154" data-end="4223"><a data-start="4154" data-end="4221" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/ef/core/">Entity Framework Core</a></p></li></ul><!--EndFragment-->
</body>
</html>Overview

The Url_Shortener project is a monolithic web application built with .NET Web API and SQL Server. It allows users to generate short URLs from long URLs and redirect users to the original URL when the short URL is visited.

Key Technologies:

.NET Web API (C#)

Entity Framework Core (Code First)

SQL Server

Monolithic Architecture

Features

Generate short URLs from long URLs

Redirect short URLs to original URLs

Store URLs in SQL Server database

Track click counts

Swagger API documentation

Architecture

Monolithic Architecture: All layers in a single project

Folders:

Controllers/ → Handles API endpoints
Services/    → Business logic
Data/        → Database context
Models/      → Entity models
DTOs/        → Data transfer objects

Flow:

Client sends a long URL via POST /api/url

UrlController calls UrlService to generate a short code

Short URL is saved in SQL Server via EF Core

GET /{shortCode} redirects to the original URL

Installation / Setup

Prerequisites:

Visual Studio 2022

.NET 8 or 7 SDK

SQL Server + SSMS

Steps:

Clone the repository:

git clone <repository-url>

Open UrlShortener.Api in Visual Studio

Update connection string in appsettings.json:

"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=UrlShortenerDb;Trusted_Connection=True;TrustServerCertificate=True"
}

Open Package Manager Console:

Add-Migration InitialCreate
Update-Database

Run the project (F5) and open Swagger for testing:

https://localhost:5001/swagger
API Endpoints

1. Create Short URL

POST /api/url
Body: { "url": "https://example.com" }
Response: { "shortUrl": "https://localhost:5001/aX3kP9" }

2. Redirect to Original URL

GET /{shortCode}
Example: GET /aX3kP9
Redirects to original URL
Database Schema

Table: ShortUrls

Column	Type	Description
Id	int	Primary Key
OriginalUrl	nvarchar	Original long URL
ShortCode	nvarchar	Generated short code
CreatedDate	datetime	Creation timestamp
ClickCount	int	Number of times URL clicked
How it Works (Short Code Generation)

Uses Guid and substring to generate 6-character short codes

Stored in the database along with original URL

Redirect fetches the original URL by ShortCode

Folder Structure
UrlShortener.Api
│
├── Controllers
│     UrlController.cs
├── Services
│     UrlService.cs
├── Data
│     AppDbContext.cs
├── Models
│     ShortUrl.cs
├── DTOs
│     CreateShortUrlRequest.cs
│     CreateShortUrlResponse.cs
├── Program.cs
├── appsettings.json
Future Improvements

Use Base62 encoding for short codes

Expiring URLs

Analytics (IP, country, browser)

Caching with Redis for high performance

Rate limiting and anti-spam measures

References

Microsoft Docs - ASP.NET Core Web API

[Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)