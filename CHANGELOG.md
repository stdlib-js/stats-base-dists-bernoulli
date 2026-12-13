# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-13)

<section class="issues">

### Closed Issues

This release closes the following issue:

[#16585](https://github.com/stdlib-js/stdlib/issues/16585)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`24408d9`](https://github.com/stdlib-js/stdlib/commit/24408d9f7495c72bb5c15c21ba52403d6b8176ce) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/median` [(#17317)](https://github.com/stdlib-js/stdlib/pull/17317) _(by Razeen Shaheed, Athan Reines)_
-   [`52358e9`](https://github.com/stdlib-js/stdlib/commit/52358e956a3c30ba30cd1507b38d0a7b4b1b6160) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/mode` [(#17318)](https://github.com/stdlib-js/stdlib/pull/17318) _(by Razeen Shaheed, Athan Reines)_
-   [`bd79680`](https://github.com/stdlib-js/stdlib/commit/bd7968008065d4cd3a4567f38c940593acff7093) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/mean` [(#17316)](https://github.com/stdlib-js/stdlib/pull/17316) _(by Razeen Shaheed)_
-   [`79ea4da`](https://github.com/stdlib-js/stdlib/commit/79ea4da7f6cddc0a17ef879eda8bc88ffc5ac029) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/kurtosis` [(#17315)](https://github.com/stdlib-js/stdlib/pull/17315) _(by Razeen Shaheed)_
-   [`4cc9668`](https://github.com/stdlib-js/stdlib/commit/4cc966878ea5e935ea81df442674af9224183075) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/pmf` [(#17319)](https://github.com/stdlib-js/stdlib/pull/17319) _(by Razeen Shaheed)_
-   [`867b531`](https://github.com/stdlib-js/stdlib/commit/867b531b43758f12be204596f43f241eea771764) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/quantile` [(#17320)](https://github.com/stdlib-js/stdlib/pull/17320) _(by Razeen Shaheed)_
-   [`ef27bb6`](https://github.com/stdlib-js/stdlib/commit/ef27bb625e67f8faaa9d60a66956ec613b203423) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/skewness` [(#17321)](https://github.com/stdlib-js/stdlib/pull/17321) _(by Razeen Shaheed)_
-   [`1671644`](https://github.com/stdlib-js/stdlib/commit/1671644aa00da331fff771a6b19909347583a8ee) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/variance` [(#17322)](https://github.com/stdlib-js/stdlib/pull/17322) _(by Razeen Shaheed)_
-   [`7a4d275`](https://github.com/stdlib-js/stdlib/commit/7a4d275af433df945b70c9eb977faf752af6a2d9) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/entropy` [(#17118)](https://github.com/stdlib-js/stdlib/pull/17118) _(by Razeen Shaheed)_
-   [`2b77c85`](https://github.com/stdlib-js/stdlib/commit/2b77c851e9e9aee69fbe672177261cb51489179f) - **refactor:** use `constants/float64/nan` in `stats/base/dists/bernoulli/cdf` [(#17117)](https://github.com/stdlib-js/stdlib/pull/17117) _(by Razeen Shaheed)_
-   [`44c4f25`](https://github.com/stdlib-js/stdlib/commit/44c4f255aef7e272827a76535fe97a80b466c878) - **chore:** fix EditorConfig lint errors [(#16587)](https://github.com/stdlib-js/stdlib/pull/16587) _(by Hayabusa)_
-   [`46654b3`](https://github.com/stdlib-js/stdlib/commit/46654b3ee14a2ded19aef7ac6b8842d0b94fd601) - **test:** migrate `stats/base/dists/bernoulli/quantile` to ULP-based assertions [(#16034)](https://github.com/stdlib-js/stdlib/pull/16034) _(by Athan Reines)_
-   [`cc13fdd`](https://github.com/stdlib-js/stdlib/commit/cc13fdde995ccedaf6ecc5f7f02ed94872aa63a2) - **test:** migrate `stats/base/dists/bernoulli/pmf` to ULP-based assertions [(#15515)](https://github.com/stdlib-js/stdlib/pull/15515) _(by Philipp Burckhardt)_
-   [`16d985e`](https://github.com/stdlib-js/stdlib/commit/16d985e8f1381b27d29cb7d7179c4eba64233392) - **test:** migrate `stats/base/dists/bernoulli/variance` to ULP-based assertions [(#15428)](https://github.com/stdlib-js/stdlib/pull/15428) _(by Divyanshu)_
-   [`6a9f5d8`](https://github.com/stdlib-js/stdlib/commit/6a9f5d82efd7f8d61dbaa82c022a416bdb508d3d) - **test:** migrate `stats/base/dists/bernoulli/mgf` to ULP-based testing [(#15407)](https://github.com/stdlib-js/stdlib/pull/15407) _(by Divyanshu)_
-   [`9b89fe3`](https://github.com/stdlib-js/stdlib/commit/9b89fe37ca379de03e9156f28b57f3cb19c14190) - **test:** migrate `stats/base/dists/bernoulli/kurtosis` to ULP-based assertions [(#15372)](https://github.com/stdlib-js/stdlib/pull/15372) _(by Athan Reines)_
-   [`28a24a0`](https://github.com/stdlib-js/stdlib/commit/28a24a0ff1e1f1a7df0d87582158f253bd7aedf3) - **test:** migrate `stats/base/dists/bernoulli/entropy` to ULP-based assertions [(#15305)](https://github.com/stdlib-js/stdlib/pull/15305) _(by Athan Reines)_
-   [`6d0ed9a`](https://github.com/stdlib-js/stdlib/commit/6d0ed9ae86c9887367af15b1d9e8970a3fb6e720) - **style:** add spaces [(#15129)](https://github.com/stdlib-js/stdlib/pull/15129) _(by Philipp Burckhardt, Athan Reines)_
-   [`6f3dfa0`](https://github.com/stdlib-js/stdlib/commit/6f3dfa03f6bcdbc14e862f445eb31b11ecfb6244) - **test:** migrate `stats/base/dists/bernoulli/cdf` to ULP-based assertions [(#15113)](https://github.com/stdlib-js/stdlib/pull/15113) _(by Aryan kumar)_
-   [`69174e0`](https://github.com/stdlib-js/stdlib/commit/69174e098bbc05ec4d00c0c3fabd96e9b9317770) - **test:** migrate `stats/base/dists/bernoulli/mean` to ULP-based assertions [(#14832)](https://github.com/stdlib-js/stdlib/pull/14832) _(by Aryan Sharma)_
-   [`f70a85c`](https://github.com/stdlib-js/stdlib/commit/f70a85c8245a8e3ca65e7e8d649b37f5f050e013) - **test:** migrate `stats/base/dists/bernoulli/stdev` to ULP-based assertions [(#14522)](https://github.com/stdlib-js/stdlib/pull/14522) _(by Philipp Burckhardt)_
-   [`017942a`](https://github.com/stdlib-js/stdlib/commit/017942a3c43b63b083de436e61df3500419950a6) - **test:** migrate `stats/base/dists/bernoulli/skewness` to ULP-based assertions [(#14391)](https://github.com/stdlib-js/stdlib/pull/14391) _(by Athan Reines)_
-   [`4a927af`](https://github.com/stdlib-js/stdlib/commit/4a927afaffbf44d28e2ac942fb5b6cfbe1455e35) - **refactor:** rename internal variable [(#13156)](https://github.com/stdlib-js/stdlib/pull/13156) _(by Philipp Burckhardt)_
-   [`dbe4c82`](https://github.com/stdlib-js/stdlib/commit/dbe4c820ea98330253b4054a5bc9b04b2293415b) - **docs:** propagate fixes to sibling packages [(#12677)](https://github.com/stdlib-js/stdlib/pull/12677) _(by Philipp Burckhardt, Athan Reines)_
-   [`f59b324`](https://github.com/stdlib-js/stdlib/commit/f59b324c3c652580e17c4c4baae8168faab8af8c) - **docs:** fix typos and copy-paste errors in `stats` TypeScript declarations [(#12482)](https://github.com/stdlib-js/stdlib/pull/12482) _(by Philipp Burckhardt, Athan Reines)_
-   [`3c1e93d`](https://github.com/stdlib-js/stdlib/commit/3c1e93d70791ae8598c0bd192986066d665a2e9d) - **refactor:** replace `isProbability` with inline range check in `stats/base/dists/bernoulli/mgf` [(#12292)](https://github.com/stdlib-js/stdlib/pull/12292) _(by Philipp Burckhardt)_
-   [`cc0ab62`](https://github.com/stdlib-js/stdlib/commit/cc0ab62448395c0044c20fa8de044752a4edace2) - **docs:** add missing trailing periods in README descriptions [(#11751)](https://github.com/stdlib-js/stdlib/pull/11751) _(by Philipp Burckhardt)_
-   [`187e141`](https://github.com/stdlib-js/stdlib/commit/187e141098635f0f2edf0f6f1289e06473ae7fcd) - **chore:** add missing `npm` engine constraint to `stats/base/dists/*/ctor` [(#11686)](https://github.com/stdlib-js/stdlib/pull/11686) _(by Philipp Burckhardt)_
-   [`49457c5`](https://github.com/stdlib-js/stdlib/commit/49457c5f87af9314c351e9af55b471e3f8d3422c) - **refactor:** reuse variance in `stats/base/dists/bernoulli/stdev` [(#11366)](https://github.com/stdlib-js/stdlib/pull/11366) _(by Om-A-osc)_
-   [`ee1f1a7`](https://github.com/stdlib-js/stdlib/commit/ee1f1a7b7d7de0dba506731a05698e0bb43b2d1c) - **docs:** fix wrong section order in `stats/base/dists` and `stats/strided` READMEs _(by Philipp Burckhardt)_
-   [`f38e8a7`](https://github.com/stdlib-js/stdlib/commit/f38e8a7b433e0e9888eb57c83f4374073089ad85) - **docs:** clean-up parameters in Julia fixtures scripts _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 8 people contributed to this release. Thank you to the following contributors:

-   Aryan Sharma
-   Aryan kumar
-   Athan Reines
-   Divyanshu
-   Hayabusa
-   Om-A-osc
-   Philipp Burckhardt
-   Razeen Shaheed

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2026-02-08)

<section class="commits">

### Commits

<details>

-   [`8cd8362`](https://github.com/stdlib-js/stdlib/commit/8cd836257e3921abc52ad245dce15642aea6288e) - **bench:** refactor to use string interpolation in `stats/base/dists/bernoulli/ctor` [(#10053)](https://github.com/stdlib-js/stdlib/pull/10053) _(by Lokesh Ranjan, Athan Reines)_
-   [`7b6aa5d`](https://github.com/stdlib-js/stdlib/commit/7b6aa5da510d61fdc069869e35128fe60e06b6f0) - **bench:** refactor to use string interpolation in `stats/base/dists/bernoulli` [(#9992)](https://github.com/stdlib-js/stdlib/pull/9992) _(by Lokesh Ranjan)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 2 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Lokesh Ranjan

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2026-01-30)

<section class="features">

### Features

-   [`5d6ed6a`](https://github.com/stdlib-js/stdlib/commit/5d6ed6a4d163bf887469537abce70ed69025c408) - add C implementation for `stats/base/dists/bernoulli/cdf` [(#3962)](https://github.com/stdlib-js/stdlib/pull/3962)
-   [`0a6c344`](https://github.com/stdlib-js/stdlib/commit/0a6c344b6922ed9d12900074f01c88aaf58855f1) - add C implementation for `stats/base/dists/bernoulli/mgf` [(#3981)](https://github.com/stdlib-js/stdlib/pull/3981)
-   [`9a3b220`](https://github.com/stdlib-js/stdlib/commit/9a3b220d5b394ff83d6e486f9b10d8f398200b0f) - add C implementation for `stats/base/dists/bernoulli/median` [(#3452)](https://github.com/stdlib-js/stdlib/pull/3452)
-   [`912f3a6`](https://github.com/stdlib-js/stdlib/commit/912f3a62fff96a395602d3606ea32b7e0fd87f7c) - add C implementation for `stats/base/dists/bernoulli/kurtosis` [(#3453)](https://github.com/stdlib-js/stdlib/pull/3453)
-   [`b46d768`](https://github.com/stdlib-js/stdlib/commit/b46d768f6c855d86450602737872db434346d02c) - add C implementation for `stats/base/dists/bernoulli/variance` [(#3893)](https://github.com/stdlib-js/stdlib/pull/3893)
-   [`54ea642`](https://github.com/stdlib-js/stdlib/commit/54ea64289b0660999c9a9becc440882cca91453a) - add C implementation for `stats/base/dists/bernoulli/pmf` [(#3974)](https://github.com/stdlib-js/stdlib/pull/3974)
-   [`766b77d`](https://github.com/stdlib-js/stdlib/commit/766b77dbec2e3aee7e59d5759382baae1db229ac) - add C implementation for `stats/base/dists/bernoulli/quantile` [(#4869)](https://github.com/stdlib-js/stdlib/pull/4869)
-   [`ae4d64e`](https://github.com/stdlib-js/stdlib/commit/ae4d64e5c3704709480e9daf7bc560163df24794) - add C implementation for `stats/base/dists/bernoulli/skewness` [(#3458)](https://github.com/stdlib-js/stdlib/pull/3458)
-   [`08c0de6`](https://github.com/stdlib-js/stdlib/commit/08c0de6c2ff48936b0fc0e364dfd0f2c40e5083f) - add C implementation for `stats/base/dists/bernoulli/entropy` [(#3449)](https://github.com/stdlib-js/stdlib/pull/3449)
-   [`3704e0c`](https://github.com/stdlib-js/stdlib/commit/3704e0cc1ae8e4f548ba2b1381e74ea7e8f042fd) - add C implementation for `@stdlib/stats-base/dists/bernoulli/stdev` [(#3683)](https://github.com/stdlib-js/stdlib/pull/3683)
-   [`06258f9`](https://github.com/stdlib-js/stdlib/commit/06258f9815f711fe5154458220c3f381d9b9134c) - add C implementation for `stats/base/dists/bernoulli/mode` [(#3450)](https://github.com/stdlib-js/stdlib/pull/3450)
-   [`5019fab`](https://github.com/stdlib-js/stdlib/commit/5019fab885f33507350e6b7ec6a61e1e283d6249) - add C implementation for `stats/base/dists/bernoulli/mean` [(#3451)](https://github.com/stdlib-js/stdlib/pull/3451)

</section>

<!-- /.features -->

<section class="issues">

### Closed Issues

A total of 14 issues were closed in this release:

[#3411](https://github.com/stdlib-js/stdlib/issues/3411), [#3412](https://github.com/stdlib-js/stdlib/issues/3412), [#3413](https://github.com/stdlib-js/stdlib/issues/3413), [#3414](https://github.com/stdlib-js/stdlib/issues/3414), [#3415](https://github.com/stdlib-js/stdlib/issues/3415), [#3416](https://github.com/stdlib-js/stdlib/issues/3416), [#3417](https://github.com/stdlib-js/stdlib/issues/3417), [#3418](https://github.com/stdlib-js/stdlib/issues/3418), [#3419](https://github.com/stdlib-js/stdlib/issues/3419), [#3420](https://github.com/stdlib-js/stdlib/issues/3420), [#3421](https://github.com/stdlib-js/stdlib/issues/3421), [#3422](https://github.com/stdlib-js/stdlib/issues/3422), [#5069](https://github.com/stdlib-js/stdlib/issues/5069), [#5860](https://github.com/stdlib-js/stdlib/issues/5860)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`f6e662c`](https://github.com/stdlib-js/stdlib/commit/f6e662c42b347d90ab8e7e77130e8288b979dc6f) - **bench:** update random value generation [(#9584)](https://github.com/stdlib-js/stdlib/pull/9584) _(by Harsh Yadav)_
-   [`b1ec70f`](https://github.com/stdlib-js/stdlib/commit/b1ec70f8a9d7a4a242cc4c2d5a8076c0db9b7ff3) - **bench:** update random value generation [(#9590)](https://github.com/stdlib-js/stdlib/pull/9590) _(by Harsh Yadav)_
-   [`e1c4c43`](https://github.com/stdlib-js/stdlib/commit/e1c4c4337a0ad754e9752546fe96ed63f51764da) - **test:** address review comments [(#9543)](https://github.com/stdlib-js/stdlib/pull/9543) _(by daksha607, Athan Reines)_
-   [`7add020`](https://github.com/stdlib-js/stdlib/commit/7add0201c13e56a0381926ccfd4073c84eaf2ed4) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`fc438e0`](https://github.com/stdlib-js/stdlib/commit/fc438e0edbad0689d6923d6f3edb959b96597662) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`11581aa`](https://github.com/stdlib-js/stdlib/commit/11581aaca8c3cb824cbb92c0c0f80e76890bdb20) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`9c21fd2`](https://github.com/stdlib-js/stdlib/commit/9c21fd20ef8b8a6a88abb96d80ea6d8e4c5434eb) - **test:** use .strictEqual() instead of .equal() _(by Philipp Burckhardt)_
-   [`47382c3`](https://github.com/stdlib-js/stdlib/commit/47382c3cda5d0001d557f837bab70cba9da43ccc) - **chore:** fix JavaScript lint errors [(#7729)](https://github.com/stdlib-js/stdlib/pull/7729) _(by Siddhesh waje, Athan Reines)_
-   [`5b3f1fe`](https://github.com/stdlib-js/stdlib/commit/5b3f1fe23bb75e6e6570f71420af877ca377dd76) - **test:** use approximate equality for native addon tests _(by Philipp Burckhardt)_
-   [`20dd4e8`](https://github.com/stdlib-js/stdlib/commit/20dd4e891d7fac27581eecb54240ae194d6076ab) - **test:** add missing skips for native add-on tests _(by Philipp Burckhardt)_
-   [`5d6ed6a`](https://github.com/stdlib-js/stdlib/commit/5d6ed6a4d163bf887469537abce70ed69025c408) - **feat:** add C implementation for `stats/base/dists/bernoulli/cdf` [(#3962)](https://github.com/stdlib-js/stdlib/pull/3962) _(by Neeraj Pathak, Philipp Burckhardt, stdlib-bot)_
-   [`0a6c344`](https://github.com/stdlib-js/stdlib/commit/0a6c344b6922ed9d12900074f01c88aaf58855f1) - **feat:** add C implementation for `stats/base/dists/bernoulli/mgf` [(#3981)](https://github.com/stdlib-js/stdlib/pull/3981) _(by Neeraj Pathak, stdlib-bot)_
-   [`0f3d5f4`](https://github.com/stdlib-js/stdlib/commit/0f3d5f4d29ea7e98d99514a65955c27977aeff36) - **chore:** clean-up _(by Athan Reines)_
-   [`51e3867`](https://github.com/stdlib-js/stdlib/commit/51e3867e1ab01fd1496c7dbf897e6ca8f3af47d0) - **chore:** clean-up _(by Athan Reines)_
-   [`9a3b220`](https://github.com/stdlib-js/stdlib/commit/9a3b220d5b394ff83d6e486f9b10d8f398200b0f) - **feat:** add C implementation for `stats/base/dists/bernoulli/median` [(#3452)](https://github.com/stdlib-js/stdlib/pull/3452) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`912f3a6`](https://github.com/stdlib-js/stdlib/commit/912f3a62fff96a395602d3606ea32b7e0fd87f7c) - **feat:** add C implementation for `stats/base/dists/bernoulli/kurtosis` [(#3453)](https://github.com/stdlib-js/stdlib/pull/3453) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`7c7c52a`](https://github.com/stdlib-js/stdlib/commit/7c7c52aee744dd5e0d46f15940f5e52dd7bc8556) - **chore:** re-enable lint rule _(by Athan Reines)_
-   [`b46d768`](https://github.com/stdlib-js/stdlib/commit/b46d768f6c855d86450602737872db434346d02c) - **feat:** add C implementation for `stats/base/dists/bernoulli/variance` [(#3893)](https://github.com/stdlib-js/stdlib/pull/3893) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`05a7000`](https://github.com/stdlib-js/stdlib/commit/05a70008553680071f010099157ea885fdfe1471) - **chore:** re-enable lint rule _(by Athan Reines)_
-   [`54ea642`](https://github.com/stdlib-js/stdlib/commit/54ea64289b0660999c9a9becc440882cca91453a) - **feat:** add C implementation for `stats/base/dists/bernoulli/pmf` [(#3974)](https://github.com/stdlib-js/stdlib/pull/3974) _(by Neeraj Pathak, Philipp Burckhardt, stdlib-bot)_
-   [`a1e230f`](https://github.com/stdlib-js/stdlib/commit/a1e230f29297caa89880e9c194c615a0400fb7bc) - **chore:** clean up cppcheck-suppress comments _(by Karan Anand)_
-   [`975de6a`](https://github.com/stdlib-js/stdlib/commit/975de6ac8cf9349a047a39921ddf3f29a9b0d77e) - **docs:** replace manual `for` loop in examples [(#6280)](https://github.com/stdlib-js/stdlib/pull/6280) _(by Karan Anand)_
-   [`766b77d`](https://github.com/stdlib-js/stdlib/commit/766b77dbec2e3aee7e59d5759382baae1db229ac) - **feat:** add C implementation for `stats/base/dists/bernoulli/quantile` [(#4869)](https://github.com/stdlib-js/stdlib/pull/4869) _(by Nishchay Rajput, Philipp Burckhardt, stdlib-bot)_
-   [`7fc07a2`](https://github.com/stdlib-js/stdlib/commit/7fc07a2122bb9e862ae7e2237dd48096051199dd) - **docs:** fix missing section tags in various READMEs [(#5322)](https://github.com/stdlib-js/stdlib/pull/5322) _(by Saurabh Singh)_
-   [`f7988d3`](https://github.com/stdlib-js/stdlib/commit/f7988d3c02e0eff3bd9bd7523b5dc975bb98dc0e) - **bench:** fix `isnan` checks in `stats/base/dists` [(#5296)](https://github.com/stdlib-js/stdlib/pull/5296) _(by Karan Anand)_
-   [`b9a2014`](https://github.com/stdlib-js/stdlib/commit/b9a2014b1181d30f86aa489ba90ad1f892ade8e8) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`84a04f3`](https://github.com/stdlib-js/stdlib/commit/84a04f3063159439b28b92c766eaf4bdcb09cf15) - **chore:** address commit comments for `bernulli/skewness` [(#5082)](https://github.com/stdlib-js/stdlib/pull/5082) _(by Saurabh Singh)_
-   [`ae4d64e`](https://github.com/stdlib-js/stdlib/commit/ae4d64e5c3704709480e9daf7bc560163df24794) - **feat:** add C implementation for `stats/base/dists/bernoulli/skewness` [(#3458)](https://github.com/stdlib-js/stdlib/pull/3458) _(by Neeraj Pathak, Philipp Burckhardt, stdlib-bot)_
-   [`f75a0ce`](https://github.com/stdlib-js/stdlib/commit/f75a0cef6a3112b166dba04c13bada9763cec350) - **chore:** use excess kurtosis consistently _(by Philipp Burckhardt)_
-   [`fd465c2`](https://github.com/stdlib-js/stdlib/commit/fd465c2f1bee458f350ed4a0bc2e008fecdd6886) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`802775e`](https://github.com/stdlib-js/stdlib/commit/802775ea028fb2a42041611187b6373b49f5f397) - **bench:** refactor random number generation in `stats/base/dists/bernoulli` [(#4775)](https://github.com/stdlib-js/stdlib/pull/4775) _(by Karan Anand, Athan Reines)_
-   [`321e49e`](https://github.com/stdlib-js/stdlib/commit/321e49e9965648f1b5eb6a840fe454959af0ec49) - **docs:** add missing periods to list items _(by Philipp Burckhardt)_
-   [`08c0de6`](https://github.com/stdlib-js/stdlib/commit/08c0de6c2ff48936b0fc0e364dfd0f2c40e5083f) - **feat:** add C implementation for `stats/base/dists/bernoulli/entropy` [(#3449)](https://github.com/stdlib-js/stdlib/pull/3449) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`ed5c4cc`](https://github.com/stdlib-js/stdlib/commit/ed5c4cccc06ad98f4de90310bf24a5a373761b43) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`b7867cb`](https://github.com/stdlib-js/stdlib/commit/b7867cbb3a4fc453e19203794402c36f19b264fd) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`318f280`](https://github.com/stdlib-js/stdlib/commit/318f28057bf00d910a656c4f315b8de17f89d3b5) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`8bf8285`](https://github.com/stdlib-js/stdlib/commit/8bf8285aba0ecbd00ae145c4c5c098cd28135814) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`ed99b85`](https://github.com/stdlib-js/stdlib/commit/ed99b8564b5ea451e094ea331eab9df470df96eb) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`0e887d5`](https://github.com/stdlib-js/stdlib/commit/0e887d567344c8a31a382266389022ec26f2bcca) - **style:** add missing spaces _(by Philipp Burckhardt)_
-   [`ff25e13`](https://github.com/stdlib-js/stdlib/commit/ff25e1324e1507cc076078e82badce7fdf7915f6) - **docs:** remove excess whitespace _(by Philipp Burckhardt)_
-   [`6bbf2d6`](https://github.com/stdlib-js/stdlib/commit/6bbf2d67034e056190594bf2bceca4eb40a66b6f) - **style:** fix indentation _(by Philipp Burckhardt)_
-   [`0756fb5`](https://github.com/stdlib-js/stdlib/commit/0756fb583ae0061031335704fdc46805f408f9c9) - **style:** remove empty lines _(by Philipp Burckhardt)_
-   [`3704e0c`](https://github.com/stdlib-js/stdlib/commit/3704e0cc1ae8e4f548ba2b1381e74ea7e8f042fd) - **feat:** add C implementation for `@stdlib/stats-base/dists/bernoulli/stdev` [(#3683)](https://github.com/stdlib-js/stdlib/pull/3683) _(by Vivek Maurya, Philipp Burckhardt)_
-   [`06258f9`](https://github.com/stdlib-js/stdlib/commit/06258f9815f711fe5154458220c3f381d9b9134c) - **feat:** add C implementation for `stats/base/dists/bernoulli/mode` [(#3450)](https://github.com/stdlib-js/stdlib/pull/3450) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`5019fab`](https://github.com/stdlib-js/stdlib/commit/5019fab885f33507350e6b7ec6a61e1e283d6249) - **feat:** add C implementation for `stats/base/dists/bernoulli/mean` [(#3451)](https://github.com/stdlib-js/stdlib/pull/3451) _(by Vivek Maurya, Athan Reines, stdlib-bot)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 10 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Harsh Yadav
-   Karan Anand
-   Neeraj Pathak
-   Nishchay Rajput
-   Philipp Burckhardt
-   Saurabh Singh
-   Siddhesh waje
-   Vivek Maurya
-   daksha607

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.2">

## 0.2.2 (2024-07-28)

<section class="commits">

### Commits

<details>

-   [`41d41e9`](https://github.com/stdlib-js/stdlib/commit/41d41e959b4eaad3c631e6898e3144a4015a5458) - **test:** include trailing newlines in Julia-generated JSON fixtures _(by Philipp Burckhardt)_
-   [`9ed7d0e`](https://github.com/stdlib-js/stdlib/commit/9ed7d0e7d57edb5ad0dfb65c944bed87d475cbf3) - **chore:** add missing trailing newlines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-24)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-14)

<section class="commits">

### Commits

<details>

-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-09-24)

<section class="features">

### Features

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - update minimum TypeScript version

</section>

<!-- /.features -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`d5fa8e8`](https://github.com/stdlib-js/stdlib/commit/d5fa8e8a6267a837a25a7027e9fe3e847bc2d1c5) - **test:** use strictEqual checks _(by Philipp Burckhardt)_
-   [`ce7e336`](https://github.com/stdlib-js/stdlib/commit/ce7e3367c0f9477773fe76dd0eca64dc6ad33c02) - **docs:** update equations _(by Philipp Burckhardt)_
-   [`37f032d`](https://github.com/stdlib-js/stdlib/commit/37f032d4a571f667ea99f6f52f60b5d736c627f3) - **docs:** render equations via math code blocks _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2022-07-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2022-02-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-08-22)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-28)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

