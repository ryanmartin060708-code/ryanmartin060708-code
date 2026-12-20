![Ryan Martin · Software engineering · Bengaluru](./assets/engineering-header.svg)

I’m a student at **Manipal Institute of Technology Bengaluru** working mostly in **Python** and **TypeScript**. I like building tools from scratch and finding an independent way to check my work.

## Featured builds

### [Black–Scholes option pricer](https://github.com/ryanmartin060708-code/black-scholes-pde)

I wrote a finite volume solver for European calls and puts and checked it with **200,000 Monte Carlo paths**. In my [benchmark](https://github.com/ryanmartin060708-code/black-scholes-pde#how-close-are-the-prices), both prices came within **a tenth of a cent** of the Black–Scholes formula.

**Why did a finer grid make the estimate worse?** I kept the number of time steps at 500 and measured the absolute error in the call price.

[![Call price error at 200, 400 and 800 cells was 0.007368, 0.000267 and 0.001507 respectively.](./assets/price-error.svg)](https://github.com/ryanmartin060708-code/black-scholes-pde/blob/main/results/data/runtime_analysis.csv)

The error at 800 cells was **5.6 times** the error at 400. [Testing each setting separately](https://github.com/ryanmartin060708-code/black-scholes-pde/blob/main/docs/methodology.md#measuring-accuracy) showed that at 400 cells, the price grid pushed the estimate up and the time steps pushed it down. The two errors nearly canceled out.

[Run locally](https://github.com/ryanmartin060708-code/black-scholes-pde#interactive-dashboard) · [Dashboard preview](https://github.com/ryanmartin060708-code/black-scholes-pde/blob/main/docs/dashboard.png) · [Solver code](https://github.com/ryanmartin060708-code/black-scholes-pde/blob/main/src/solvers/pde_solver.py)

### [gitmini](https://github.com/ryanmartin060708-code/gitmini)

I built a Git-inspired version control system in Python with SHA-256 object storage, Myers’ diff algorithm and three-way merges. The CLI and React dashboard share one engine, so I can commit in the terminal and inspect the diff in the browser.

**Which changes survive a merge?** In this [test case](https://github.com/ryanmartin060708-code/gitmini/blob/main/backend/tests/test_merge_diff.py#L31-L33), each letter represents one line. Two branches edit different lines, so gitmini keeps both changes.

[![The base file contains a, b, c. One branch capitalizes a, the other capitalizes c, and the merged file contains A, b, C.](./assets/merge.svg)](https://github.com/ryanmartin060708-code/gitmini/blob/main/docs/algorithms.md#merge)

I [test my diff implementation](https://github.com/ryanmartin060708-code/gitmini/blob/main/backend/tests/test_merge_diff.py#L16-L28) on **100 random input pairs**. Each diff has to reconstruct both inputs and match the minimum edit count computed by a second algorithm.

[Run locally](https://github.com/ryanmartin060708-code/gitmini#run-gitmini-locally) · [Commit graph](https://github.com/ryanmartin060708-code/gitmini/blob/main/docs/screenshots/commit-graph.png) · [Diff code](https://github.com/ryanmartin060708-code/gitmini/blob/main/backend/gitmini/core/diff.py)

## Selected projects

- **[Black–Scholes dashboard](https://github.com/ryanmartin060708-code/black-scholes-pde)** · Explore how volatility changes option prices with Streamlit and Plotly. [Try an example](https://github.com/ryanmartin060708-code/black-scholes-pde#try-different-pricing-settings)
- **[PDF Wizard](https://github.com/ryanmartin060708-code/pdfwizard)** · Crop, reorder and convert images to PDF without uploading them. [Open app](https://pdfwizard-murex.vercel.app/)
- **[India Disaster Dashboard](https://github.com/ryanmartin060708-code/Disaster-dashboard)** · Map weather, flood zones and relief camps with Leaflet. [Open map](https://disaster-dashboard-psi.vercel.app/)
- **[Mintly](https://github.com/ryanmartin060708-code/expensetracker101)** · Track spending against monthly budgets in a Next.js app. [Open app](https://expensetracker101-beta.vercel.app/)
- **[QR Code Generator](https://github.com/ryanmartin060708-code/qrcodegen)** · Preview and download a QR code for any URL. [Open app](https://qrcodegen-six.vercel.app/)

## Machine learning

- **[Support-Vector Networks](https://github.com/ryanmartin060708-code/support-vector-networks-reproduction)** · I reproduced Cortes and Vapnik’s 1995 method in Python and applied it to handwritten digits.
- **[PCA from scratch](https://github.com/ryanmartin060708-code/principal-component-analysis)** · I used NumPy to reduce the dimensions of a dataset and reconstruct it from its principal components.
- **[Credit card fraud detection](https://github.com/ryanmartin060708-code/credit-fraud-detection)** · I compared six classifiers and built a Streamlit app to score batches of transactions.

---

[All repositories](https://github.com/ryanmartin060708-code?tab=repositories&sort=updated) · [Merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aryanmartin060708-code&type=pullrequests) · [Black–Scholes commits](https://github.com/ryanmartin060708-code/black-scholes-pde/commits/main/) · [gitmini commits](https://github.com/ryanmartin060708-code/gitmini/commits/main/)
