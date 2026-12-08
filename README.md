<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wong Ka Yin, Victoria | Personal Website</title>
<style>
  :root{
    --bg:#ffffff; --panel:#f6f8fa; --text:#1f2328; --muted:#59636e; --line:#d8dee4;
    --accent:#1f4e79; --accent-soft:#e8f0f8; --tag:#eef1f4;
  }
  @media (prefers-color-scheme: dark){
    :root{ --bg:#0d1117; --panel:#161b22; --text:#e6edf3; --muted:#9198a1; --line:#30363d;
      --accent:#79b8ff; --accent-soft:#1b2a3a; --tag:#21262d; }
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--text);
    font:16px/1.6 -apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif}
  a{color:var(--accent);text-decoration:none} a:hover{text-decoration:underline}
  nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line);z-index:5}
  nav .wrap{display:flex;gap:20px;align-items:center;overflow-x:auto;padding:12px 16px;max-width:1040px;margin:0 auto}
  nav .brand{font-weight:700;color:var(--text);white-space:nowrap;margin-right:auto}
  nav a{white-space:nowrap;font-size:15px}
  .layout{max-width:1040px;margin:0 auto;padding:32px 16px;display:grid;grid-template-columns:240px 1fr;gap:48px}
  aside{position:sticky;top:76px;align-self:start}
  .avatar{width:120px;height:120px;border-radius:50%;background:var(--accent-soft);color:var(--accent);
    display:flex;align-items:justify-content;align-items:center;justify-content:center;font-size:40px;font-weight:700;margin-bottom:14px}
  aside h2{margin:0;font-size:22px} aside p{margin:6px 0;color:var(--muted);font-size:14px}
  aside ul{list-style:none;padding:0;margin:14px 0 0;font-size:14px} aside li{margin:6px 0}
  main section{padding-bottom:28px;margin-bottom:28px;border-bottom:1px solid var(--line)}
  main section:last-child{border-bottom:0}
  h1{font-size:34px;line-height:1.2;margin:0 0 6px}
  h3.sec{font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin:0 0 16px}
  .lead{font-size:18px;color:var(--muted);margin:0 0 16px}
  .targets{display:flex;flex-wrap:wrap;gap:8px;margin:0 0 20px;padding:0;list-style:none}
  .targets li{background:var(--accent-soft);color:var(--accent);padding:4px 12px;border-radius:999px;font-size:14px;font-weight:600}
  .btns{display:flex;flex-wrap:wrap;gap:10px}
  .btn{border:1px solid var(--accent);padding:8px 16px;border-radius:6px;font-weight:600;font-size:15px}
  .btn.primary{background:var(--accent);color:var(--bg)}
  .item{margin-bottom:22px} .item:last-child{margin-bottom:0}
  .item-head{display:flex;justify-content:space-between;flex-wrap:wrap;gap:4px 16px}
  .item h4{margin:0;font-size:17px} .when{color:var(--muted);font-size:14px}
  .item .role{color:var(--muted);font-size:15px;margin:2px 0 6px}
  .item ul{margin:6px 0 0;padding-left:20px}
  .cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:18px;display:flex;flex-direction:column}
  .card h4{margin:0 0 6px;font-size:17px}
  .card p{margin:0 0 10px;font-size:15px}
  .tags{display:flex;flex-wrap:wrap;gap:6px;margin:0 0 10px}
  .tags span{background:var(--tag);border-radius:4px;padding:2px 8px;font-size:12px;color:var(--muted)}
  .card .links{margin-top:auto;font-size:14px;display:flex;gap:14px}
  .ph{background:#fff4d6;color:#5c4400;padding:0 4px;border-radius:3px;font-size:.92em}
  .skills{display:grid;grid-template-columns:140px 1fr;gap:6px 16px;margin:0}
  .skills dt{font-weight:600} .skills dd{margin:0}
  footer{text-align:center;color:var(--muted);font-size:13px;padding:24px 16px;border-top:1px solid var(--line)}
  @media (max-width:760px){
    .layout{grid-template-columns:1fr;gap:24px;padding-top:24px}
    aside{position:static;display:flex;gap:16px;align-items:center;flex-wrap:wrap}
    .avatar{width:80px;height:80px;font-size:28px;margin:0}
    aside ul{width:100%;display:flex;flex-wrap:wrap;gap:4px 16px;margin-top:4px} aside li{margin:0}
    h1{font-size:28px}
    .skills{grid-template-columns:1fr} .skills dd{margin-bottom:8px}
  }
</style>
</head>
<body>

<nav><div class="wrap">
  <a class="brand" href="#top">Victoria Wong</a>
  <a href="#experience">Experience</a>
  <a href="#projects">Projects</a>
  <a href="#education">Education</a>
  <a href="#leadership">Leadership</a>
  <a href="#skills">Skills</a>
  <a href="#contact">Contact</a>
</div></nav>

<div class="layout" id="top">
  <aside>
    <div class="avatar" aria-hidden="true">VW</div>
    <div>
      <h2>Wong Ka Yin, Victoria</h2>
      <p>Bachelor of Accounting and Finance<br>The University of Hong Kong (2022–2026)</p>
      <p>Hong Kong</p>
    </div>
    <ul>
      <li><a href="https://www.linkedin.com/in/victoria-wong-475028240" target="_blank" rel="noopener">LinkedIn</a></li>
      <li><a href="https://github.com/<username>" target="_blank" rel="noopener">GitHub</a></li>
      <li><a href="#contact">Email</a></li>
    </ul>
  </aside>

  <main>
    <section>
      <h1>Hi, I'm Victoria.</h1>
      <p class="lead">Accounting and Finance graduate from HKU with experience in audit, financial data analysis, and accounting operations.</p>
      <ul class="targets">
        <li>Audit &amp; Assurance</li>
        <li>Financial &amp; Data Analytics</li>
        <li>Accounting &amp; Finance</li>
      </ul>
      <div class="btns">
        <a class="btn primary" href="https://www.linkedin.com/in/victoria-wong-475028240" target="_blank" rel="noopener">LinkedIn</a>
        <a class="btn" href="https://github.com/<username>" target="_blank" rel="noopener">GitHub</a>
        <a class="btn" href="#contact">Email Me</a>
      </div>
    </section>

    <section id="experience">
      <h3 class="sec">Professional Experience</h3>
      <div class="item">
        <div class="item-head"><h4>PricewaterhouseCoopers Hong Kong (PwC HK) — Core Assurance Intern, Institutional Group</h4><span class="when">Jan 2025 – May 2025</span></div>
        <ul>
          <li>Performed audit work across media, asset management, and global consumer brands.</li>
          <li>Conducted fluctuation analysis on 3+ balance sheet items and 5+ income statement items by reviewing financial reports, summarizing management reports for seniors, and identifying 2 valuation risks.</li>
          <li>Executed substantive tests on 6 items by reviewing 80+ bank confirmations, contacting 30+ accounts receivable, and vouching 300+ documents, with 100% of test results verified and approved by the manager.</li>
          <li>Conducted physical inventory counts at period-end, reconciled physical counts with computer records, investigated discrepancies, and drafted 3+ stock-take reports.</li>
          <li>Performed cut-off, transaction, and matching tests, improving efficiency by 65% by identifying 7 misreported transactions.</li>
        </ul>
      </div>
      <div class="item">
        <div class="item-head"><h4>PricewaterhouseCoopers Hong Kong (PwC HK) — Core Assurance Intern, Institutional Group</h4><span class="when">Jan 2023 – Mar 2023</span></div>
        <ul>
          <li>Verified approved dividends by reviewing board minutes and annual returns.</li>
          <li>Applied PwC audit methodology to substantive tests across cash, accounts receivable, and operating expenses to support accuracy and completeness.</li>
          <li>Supported on-site reviews of statutory records and internal controls, reported findings to the manager, and maintained client relationships.</li>
        </ul>
      </div>
      <div class="item">
        <div class="item-head"><h4>Philip Poon and Partners CPA Limited — Summer Audit Intern</h4><span class="when">Jul 2022 – Aug 2022</span></div>
        <ul>
          <li>Calculated materiality for 27+ private companies and identified 6+ post-period-end immaterial expenses by reviewing 200+ bank statements and following up with clients.</li>
          <li>Prepared drafts for 18+ financial statements and tax computations confirmed by the manager with a 97% accuracy rate, while identifying 9+ errors in other drafts during review.</li>
        </ul>
      </div>
      <div class="item">
        <div class="item-head"><h4>CNT &amp; Co., Certified Public Accountants — Accountant Summer Intern</h4><span class="when">May 2022 – Jun 2022</span></div>
        <ul>
          <li>Set up accounting accounts and verified completeness and accuracy of accounting data and vouchers.</li>
          <li>Prepared financial statements and processed 1,000+ invoices with a 98.3% accuracy rate.</li>
          <li>Organized accounting records, backed up financial software data, managed contracts, and updated ledgers, improving operational efficiency by 30%.</li>
        </ul>
      </div>
    </section>

    <section id="projects">
      <h3 class="sec">Projects</h3>
      <div class="cards">
        <article class="card">
          <h4>ACCT 3112 Final Project</h4>
          <div class="tags"><span>R</span><span>R Markdown</span><span>Data Analytics</span></div>
          <p>Replace this description with your research question, data source (in words), methods, and main findings from your course analysis.</p>
          <p><strong>Finding:</strong> <span class="ph">[Add your key takeaway here]</span></p>
          <div class="links">
            <a href="https://<username>.github.io/<repo-name>/" target="_blank" rel="noopener">Live report</a>
            <a href="https://github.com/<username>/<repo-name>" target="_blank" rel="noopener">Code on GitHub</a>
          </div>
        </article>
      </div>
    </section>

    <section id="education">
      <h3 class="sec">Education</h3>
      <div class="item">
        <div class="item-head"><h4>The University of Hong Kong</h4><span class="when">Sep 2022 – Jun 2026</span></div>
        <div class="role">Bachelor of Accounting and Finance</div>
        <ul>
          <li>Relevant Courses: Investments and Portfolio Analysis, Analysis of Economic Data, Computer Programming</li>
          <li>Awards &amp; Honours: CMB Wing Lung Bank Scholarship, HKU SPACE 2021–2022 Principal's Honors List, College Principal's Recommendation Scheme (HKU)</li>
        </ul>
      </div>
      <div class="item">
        <div class="item-head"><h4>The University of Hull (United Kingdom)</h4><span class="when">Exchange</span></div>
        <div class="role">Exchange Student</div>
        <ul>
          <li>Relevant Courses: Risk Management, Global Markets and Investment Bank</li>
        </ul>
      </div>
    </section>

    <section id="leadership">
      <h3 class="sec">Leadership &amp; Activities</h3>
      <div class="item">
        <div class="item-head"><h4>Secretary, Leo Club of Wan Chai</h4><span class="when">Aug 2020 – Jun 2021</span></div>
        <ul>
          <li>Executed tasks assigned by the president, promoted club activities, and helped plan 10+ club events.</li>
          <li>Gathered member feedback, proposed solutions, and coordinated across the team to support smooth execution.</li>
        </ul>
      </div>
      <div class="item">
        <div class="item-head"><h4>President, Class Club Committee</h4><span class="when">Sep 2019 – Jun 2021</span></div>
        <ul>
          <li>Led and coordinated a group of 30+ students against club plans, achieving a 100% target completion rate.</li>
        </ul>
      </div>
    </section>

    <section id="skills">
      <h3 class="sec">Skills &amp; Interests</h3>
      <dl class="skills">
        <dt>Technical</dt><dd>R, R Markdown, Python, Microsoft Office (Excel, Word, PowerPoint), Sage 50 Accounting (Peachtree), X-Mind, Research</dd>
        <dt>Languages</dt><dd>English (IELTS Grade 7: Listening 8, Reading 7), Chinese (IGCSE Grade 9)</dd>
        <dt>Interests</dt><dd>Piano (Grade 8), Volunteering (400+ hours)</dd>
      </dl>
    </section>

    <section id="contact">
      <h3 class="sec">Contact</h3>
      <p>Feel free to reach out via email at <a href="mailto:wky1125@connect.hku.hk">wky1125@connect.hku.hk</a> or connect on <a href="https://www.linkedin.com/in/victoria-wong-475028240" target="_blank" rel="noopener">LinkedIn</a>.</p>
    </section>
  </main>
</div>

<footer>Built with GitHub Pages.</footer>
</body>
</html>
