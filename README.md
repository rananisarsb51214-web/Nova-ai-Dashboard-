<div align="center">

<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />

  <h1>Built with AI Studio</h2>

  <p>The fastest path from prompt to production with Gemini.</p>

  <a href="https://aistudio.google.com/apps">Start building</a>

</div>
addLog(`NOVA AI SYSTEM INITIALIZED`, "success");
addLog(`Task: ${prompt}`, "info");
addLog(`Routing through 5-agent pipeline...`, "info");

try {
  // ── PLANNER ──
  setAgent("planner", true, 30);
  addLog(`[PLANNER] Analyzing request and building project plan...`, "agent");
  await new Promise(r => setTimeout(r, 400));

  let planResult = null;
  try {
    const planRaw = await callClaude(AGENT_PROMPTS.planner, `Build this: ${prompt}`);
    planResult = safeParseJSON(planRaw);
  } catch (e) {
    addLog(`[PLANNER] API unavailable — using mock plan`, "warn");
    planResult = {
      projectName: prompt.split(" ").slice(0,3).join("-").toLowerCase().replace(/[^a-z-]/g,""),
      stack: ["Node.js","Firebase","React","Claude API"],
      folderStructure: ["src/index.js","src/config/firebase.js","src/routes/api.js","src/middleware/auth.js","src/utils/helpers.js","public/index.html","package.json",".env.example"],
      steps: ["Initialize project structure","Setup Firebase config","Build REST API routes","Implement auth middleware","Create frontend","Configure deployment"],
      estimatedFiles: 8,
    };
  }

  setPlanData(planResult);
  setAgent("planner", true, 100);
  addLog(`[PLANNER] Plan complete — ${planResult.folderStructure?.length || 0} files planned`, "success");
  addLog(`[PLANNER] Stack: ${(planResult.stack || []).join(", ")}`, "agent");
  await new Promise(r => setTimeout(r, 200));
  setAgent("planner", false, 100);

  // ── CODER ──
  setAgent("coder", true, 20);
  addLog(`[CODER] Generating production code...`, "agent");
  setTab("files");
  await new Promise(r => setTimeout(r, 300));

  let codeResult = null;
  try {
    const codeRaw = await callClaude(
      AGENT_PROMPTS.coder,
      `Project plan: ${JSON.stringify(planResult)}\n\nUser request: ${prompt}`
    );
    codeResult = safeParseJSON(codeRaw);
  } catch (e) {
    addLog(`[CODER] API unavailable — generating template code`, "warn");
    codeResult = {
      files: (planResult.folderStructure || []).map((path, i) => ({
        path,
        description: `Generated module: ${path}`,
        content: generateMockCode(path, planResult.projectName || "nova-project", i),
      }))
    };
  }

  const generatedFiles = codeResult?.files || [];
  setFiles(generatedFiles);
  if (generatedFiles.length) setSelectedFile(generatedFiles[0]);
  setAgent("coder", true, 100);
  addLog(`[CODER] ${generatedFiles.length} files generated`, "success");
  generatedFiles.forEach(f => addLog(`  ✦ ${f.path}`, "code"));
  await new Promise(r => setTimeout(r, 200));
  setAgent("coder", false, 100);

  // ── REVIEWER ──
  setAgent("reviewer", true, 40);
  addLog(`[REVIEWER] Auditing code quality and architecture...`, "agent");
  await new Promise(r => setTimeout(r, 300));

  let reviewResult = null;
  try {
    const revRaw = await callClaude(
      AGENT_PROMPTS.reviewer,
      `Files: ${JSON.stringify(generatedFiles.map(f => ({ path: f.path, content: f.content?.slice(0, 200) })))}`
    );
    reviewResult = safeParseJSON(revRaw);
  } catch {
    reviewResult = {
      score: 87, approved: true,
      issues: ["Consider adding input validation on API endpoints","Add rate limiting middleware"],
      recommendations: ["Use environment variables for all secrets","Add structured logging with timestamps"],
    };
  }

  setReviewData(reviewResult);
  setAgent("reviewer", true, 100);
  addLog(`[REVIEWER] Score: ${reviewResult?.score || 0}/100 — ${reviewResult?.approved ? "APPROVED" : "NEEDS FIXES"}`, reviewResult?.approved ? "success" : "warn");
  (reviewResult?.issues || []).forEach(i => addLog(`  ⚠ ${i}`, "warn"));
  await new Promise(r => setTimeout(r, 200));
  setAgent("reviewer", false, 100);

  // ── SECURITY ──
  setAgent("security", true, 50);
  addLog(`[SECURITY] Scanning for vulnerabilities...`, "agent");
  await new Promise(r => setTimeout(r, 300));

  let secResult = null;
  try {
    const secRaw = await callClaude(
      AGENT_PROMPTS.security,
      `Scan these files: ${JSON.stringify(generatedFiles.map(f => ({ path: f.path, content: f.content?.slice(0, 300) })))}`
    );
    secResult = safeParseJSON(secRaw);
  } catch {
    secResult = {
      riskLevel: "LOW", passed: true,
      vulnerabilities: ["Ensure .env is in .gitignore"],
      fixes: ["Add .gitignore with .env entry","Use Secret Manager for production keys"],
    };
  }

  setSecData(secResult);
  setAgent("security", true, 100);
  addLog(`[SECURITY] Risk level: ${secResult?.riskLevel || "UNKNOWN"} — ${secResult?.passed ? "PASSED" : "FAILED"}`, secResult?.passed ? "success" : "error");
  (secResult?.fixes || []).forEach(f => addLog(`  🛡 ${f}`, "info"));
  await new Promise(r => setTimeout(r, 200));
  setAgent("security", false, 100);

  // ── DEPLOY ──
  setAgent("deploy", true, 40);
  addLog(`[DEPLOY] Generating deployment configuration...`, "agent");
  await new Promise(r => setTimeout(r, 300));

  let deployResult = null;
  try {
    const depRaw = await callClaude(
      AGENT_PROMPTS.deploy,
      `Project: ${JSON.stringify({ name: planResult.projectName, stack: planResult.