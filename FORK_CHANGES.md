# Divergence from jrkerns/pylinac
Based on upstream 3.52.0 (f0def2ed). Last synced: 2026-12-21.

## Upstreamable
| Branch/commits | Change |  Status |
|---|---|---|
| 23d1f7d2/627-fix-pdfs |Reduce header line spacing to 1.25. | PR 632 |
| 821265ea/627-fix-pdfs |Reset temporary file delete to True | PR 632 |
| e924ff69/627-fix-pdfs |Modify TRS398Photon.publish_pdf and TRS398Electron.publish_pdf to allow floating text and graphics. Made font consistent with other reports. Added custom logo. | PR 632 |
| 39dfcc3e/627-fix-pdfs |Add TRS398 electron test to test_pdf | PR 632 |
| 4a7ec717/627-fix-pdfs |Add TRS398 photon test to test_pdf | PR 632 |
| d1ae548e/627-fix-pdfs |Fix header not distinguishing string properly. | PR 632 |
| 76bc50a3/627-fix-pdfs |Modify TG51Photon.publish_pdf, TG51ElectronLegacy.publish_pdf and TG51ElelctronModern.publish_pdf to allow floating text and graphics. Made font consistent with other reports. Added custom logo. | PR 632 |
| 9fd1ab0c/627-fix-pdfs |Add tg51 electron modern test | PR 632 |
| 7911dd0c/627-fix-pdfs |Add tg51 electron legacy test | PR 632 |
| 73d402c8/627-fix-pdfs |Fix title if it is already split into a list. | PR 632 |
| e029ed56/627-fix-pdfs |Add tg51 photon test | PR 632 |
| 37e445ae/627-fix-pdfs |Tweak test_add_image to improve layout and set DELETE to true. | PR 632 |
| 1a0a73ce/627-fix-pdfs |Tweak ImagePhantomBase.publish_pdf and StandardImagingFC2 to improve layout. | PR 632 |
| 2b5f644c/627-fix-pdfs |Tweak PicketFence.publish_pdf to improve layout. | PR 632 |
| b4b22cbe/627-fix-pdfs |Tweak Dynalog.publish_pdf and TrajectoryLog.publish_pdf to improve and fix layout. | PR 632 |

Based on upstream 3.51.0 (a31a2f59). Last synced: 2026-11-22. |

## Upstreamable
| Branch/commits | Change |  Status |
|---|---|---|
| 84c56df5/627-fix-pdfs | Tweak GEHeliosCTDaily.publish_pdf to improve layout. Not tested.| PR 632 |
| 023e4c2d/627-fix-pdfs | Tweak FieldProfileAnalysis.publish_pdf to improve layout.| PR 632 |
| f78a5751/627-fix-pdfs | Tweak FieldAnalysis.publish_pdf to improve layout.| PR 632 |
| 647044a6/627-fix-pdfs | Tweak CatPhantBase.publish_pdf to improve layout.| PR 632 |
| b32f2bb7/627-fix-pdfs | Tweak CheesePhantomBase.publish_pdf to centre image.| PR 632 |
| 7381c3ba/627-fix-pdfs | Modify VMATBase.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| dcdf46b7/627-fix-pdfs | Modify Starshot.publish_pdf to centre images.| PR 632 |
| 5f024d48/627-fix-pdfs | Change image default location from MARGIN.Left to centre between margins.| PR 632 |
| b4d9805b/627-fix-pdfs | Modify Starshot.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| 9c75f7c5/627-fix-pdfs | Modify QuartDVT.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| 3c0c3a2a/627-fix-pdfs | Modify ACRDigitalMammography.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| 884325c4/627-fix-pdfs | Wrap and centre header to avoid overwriting logo and metadata.| PR 632 |
| c323a5a9/627-fix-pdfs | Add ACRDigitalMammography test to test_pdf.py| PR 632 |
| 62bc59f9/627-fix-pdfs | Merge branch '#629-Add-ACRDigitalMammography' into 627-fix-pdfs| PR 632 |
| 1a039985/#629-Add-ACRDigitalMammography | Add ACRDigitalMammography to __init__.py| PR 630 |
| e995a17e/627-fix-pdfs | Modify ImagePhantomBase.publish_pdf and StandardImagingFC2.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| c9f5a29f/627-fix-pdfs | Fix pagination if last line is at the end of the page.| PR 632 |
| 822faad6/627-fix-pdfs | Modify PicketFence.publish_pdf to allow floating text and graphics. Made font consistent with other reports.| PR 632 |
| 0819fe56/627-fix-pdfs | Fix Dynalog and Trajectorylog showing previous open plots| PR 632 |
| 63e2f754/627-fix-pdfs | Modify Dynalog.publish_pdf and TrajectoryLog.publish_pdf to allow floating text and graphics.| PR 632 |
| da0215ca/627-fix-pdfs | Add TrajectoryLog test to test_pdf.py| PR 632 |
| 66d04978/627-fix-pdfs | Fix single line text not resetting current_height| PR 632 |
| e1b9f71c/627-fix-pdfs | Add test for current_height getter and setter to test_add_image| PR 632 |
| 166329ac/627-fix-pdfs | Add current_height getter and setter to PylinacCanvas| PR 632 |
| 6e5201ca/627-fix-pdfs | Modify GEHeliosDaily.publish_pdf to allow floating text and graphics. Not tested.| PR 632 |
| 79da5c32/627-fix-pdfs | Modify FieldProfileAnalysis.publish_pdf to allow floating text and graphics. Make font consistent with other reports.| PR 632 |
| 853e741b/627-fix-pdfs | Add test_field_profile_analysis to test_pdf.py| PR 632 |
| e24eb0d0/627-fix-pdfs | Modify field_analysis publish_pdf for floating text and graphics.| PR 632 |
| 2c73e1a3/627-fix-pdfs | Add metadata and notes to tests in test_pdf| PR 632 |
| e21e46f4/627-fix-pdfs | Modify CheesePhantomBase.publish_pdf for floating text and graphics and make font consistent with other reports.| PR 632 |
| 9d249733/627-fix-pdfs | Add logo to ACR MRI Large see issue #582, #583, PR #586| PR 632 |
| 2a867fae/627-fix-pdfs | Add TomoCheese test to test_pdf.py| PR 632 |
| fe2845ac/627-fix-pdfs | Modify ACRCT.publish_pdf and ACRMRILarge.publish_pdf to use floating text and graphics and tidy. ACRCT is not tested.| PR 632 |
| 48c44371/627-fix-pdfs | Remove custom logo from normal tests| PR 632 |
| fa8a1f52/627-fix-pdfs | Allow temp files to be made persistent and use temp files for layout tests.| PR 632 |
| 66361ba2/627-fix-pdfs | Add documentation and usage.| PR 632 |
| 073c0a2c/627-fix-pdfs | Restore metadata behaviour if location passed. Default is no location.| PR 632 |
| 37737802/627-fix-pdfs | Merged in docs/3-51-release-notes (pull request #761)| PR 632 |
| 698fbc58/627-fix-pdfs | Document the version-only Pylinac 3.51.0 release| PR 632 |
| bd568717/627-fix-pdfs | Tidy up CatPhanBase.publish_pdf| PR 632 |
| 2c1ab68d/627-fix-pdfs | Modify CatPhanBase.publish_pdf to use floating text and graphics| PR 632 |
| d163d043/627-fix-pdfs | Fix add_image pagination| PR 632 |
| 34aa7c0d/627-fix-pdfs | Modify WinstonLutz.publish_pdf to use floating text and graphics.| PR 632 |
| 6e542746/627-fix-pdfs | Implement running line positioning for text and graphics. Implement margins. Define header and footer for generate_pylinac_template. Put metadata in header right.| PR 632 |
| c45e59c5/610-fix-cloud-calls | Move get_file_from_cloud_test_repo to test classes and refactor test_plan_generator.py| PR 628 |
| 22e8dacf/610-fix-cloud-calls | Move get_file_from_cloud_test_repo to test classes and refactor test_image.py| PR 628 |
| 5170c11e/610-fix-cloud-calls | Fix typo in test_acr.py commit 10d9d1b8| PR 628 |
| efc5a762/610-fix-cloud-calls | Comment out folder pre load in test_logs.py| PR 628 |
| 24b3f548/610-fix-cloud-calls | Set LOCAL_TEST_DIR to absolute path in utils.py| PR 628 |
| 9713163d/610-fix-cloud-calls | Comment out folder preload for test_helios.py| PR 628 |
| 10d9d1b8/610-fix-cloud-calls | Comment out folder preload for test_acr.py| PR 628 |
| 3257675e/610-fix-cloud-calls | Move get_file_from_cloud_test_repo to SetUp for test_dlg.py| PR 628 |
| 37195307/610-fix-cloud-calls | Comment out cloud call to preload dir for test_cbct.py| PR 628 |
| 1847f6e8/610-fix-cloud-calls | Move get_file_from_cloud_test_repo to setUpClass for CircleProfileTestMixin| PR 628 |

| Change | Branch/commits | Status |
|---|---|---|
| Add regression tests for LazyZipDicomImageStack  | 624-DCM-image-order/19cc6173 | PR 626 |
| Fix LazyZipDicomImageStack for no ImagePositionPatient and backup image ordering  | 624-DCM-image-order/aac1e123 | PR 626 |
| Add regression tests for LazyDicomImageStack  | 624-DCM-image-order/22d742ff | PR 626 |
| Include commit 03945975 from PR 550  | 624-DCM-image-order/baee73d4 | PR 626 |
| Include commit 35b552cb from PR 550  | 624-DCM-image-order/c50740fb | PR 626 |

Based on upstream 3.50.0 (5c6a17c0). Last synced: 2026-11-18.

## Upstreamable
| Change | Branch/commits | Status |
|---|---|---|
| Add regression test for LazyZipDicomImageStack  | 551-DCM-stackorder-revised/ed9c803b | PR 623 |
| Include commit 4442b17c from PR 609  | 551-DCM-stackorder-revised/47df83fd | PR 623 |
| Include commit 4c0e6ff0 from PR 610  | 551-DCM-stackorder-revised/47df83fd | PR 623 |
| Cherry pick changes from DCM-stackorder-551 | 551-DCM-stackorder-revised/013d72d1 | PR 623 |

## Fork-specific (do not upstream)
| Change | Reason |
|---|---|

