# Item Regression Agent — Frontend Architecture

## 1. Entry point and navigation

- Add an **Item Regression** button beside **Generate Test Case** on the JIRA Tickets page.
- Enable it only when exactly one ticket is selected; keep it disabled when zero or more than one are selected.
- On click, pass the selected JIRA issue context and navigate to the regression page.
- Preserve the existing **Generate Test Case** behavior.
- The current app selects views using local state. `react-router-dom` is already a client dependency but is not currently used by `App.jsx`. Add a dedicated `/item-regression` route and pass issue context in route state. Redirect to the app home if the route is loaded without selected issue context.
- **Back To Home** returns to the originating app page when available; otherwise navigate to app home.

## 2. Regression page layout

- **Title:** `RAG | I-R-A`
- **Top left:** `Back To Home` button.
- **Top right:** `Export` menu with `Excel` and `PDF` choices.
- **Body:** search result table with local pagination, following existing MUI patterns.
- **Columns, in order:**
  1. TC ID
  2. TC Desc
  3. AI Score
  4. AI Evaluation/ Reasoning for the Score
  5. AI Priority
  6. Result
  7. To Be Included
- **Result:** regression recommendation, `Relevant` or `Not Relevant`; it is not an execution outcome.
- **Inclusion default:** `Yes` for AI Score ≥70 and `No` otherwise.

## 3. Testcase detail popup

- Render **TC ID** as a hyperlink.
- On activation, open a read-only popup titled `<TC ID> - <TC Desc>`.
- Display the detail table with columns: **Steps**, **Expected Result**, **Actual Result**, **Evidence/ Snaps**, **Priority**, **Executed By**, **Executed On**, **Result**.
- Display unavailable execution values as `NA`; the existing testcase data source does not contain those execution fields.
- Include a **CLOSE** button that closes the popup.

## 4. Export behavior

- The **Export** menu exposes **Excel** and **PDF**.
- Export only table rows whose **To Be Included** value is `Yes`.
- Excel contains testcase details; PDF contains the seven search-result columns.
- Generate the download using the backend export endpoint so inclusion filtering and filename generation follow the backend contract.
- Filename: `<IssueKey>_DDMMYYYY_HHMMSS.xlsx` or `.pdf`, using Asia/Kolkata time and the issue key (or ticket ID if issue key is unavailable). Example: `Scrum-10_26102026_110606.xlsx`.

## 5. API interaction sequence

1. Submit selected JIRA issue context to issue validation.
2. Submit validated context and candidate limit to candidate retrieval.
3. Submit retrieved candidates and issue context to evaluation.
4. Submit evaluation results to inclusion-decision calculation.
5. Save final results and decisions to the JSON run log.
6. Load saved results for the table or page restoration.
7. Fetch testcase detail by TC ID when its hyperlink is clicked.
8. Request Excel or PDF export and download the binary response.

For asynchronous phases returning HTTP `202`, retain `jobId`, show progress, poll the job-status endpoint, and continue the chain after completion. For a synchronous phase response, continue immediately. Show explicit validation, dependency, empty-result, and export errors rather than displaying success-shaped fallback content.

## 6. Frontend verification checkpoints

- **JIRA entry:** disabled at zero and multiple selections; enabled at exactly one.
- **Navigation:** selected issue context reaches the regression view; missing context returns to home; Back To Home works.
- **Results:** all seven requested columns render and local pagination operates.
- **Details:** TC ID opens the correct read-only testcase; missing execution data displays `NA`; CLOSE dismisses the popup.
- **Inclusion:** boundary scores 69 and 70 map to `No` and `Yes`.
- **Exports:** both formats include only `Yes` rows and use the issue-key timestamp filename.
