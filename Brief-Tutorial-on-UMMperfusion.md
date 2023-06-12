# Brief Tutorial on UMMperfusion


## Input Requirements
To analyze (preclinical) image data with UMMPerfusion, the image data need to be converted into DICOM prior to the analysis. Visual inspection is required to check that all slices are aligned as time advances. Slices with clear motion artifacts should be removed. More robustly, data with slight movements can be recovered by coregistration images to suitable baseline image(s).

## Example step by step walk through for the Deconvolution Analysis
The following steps are based on the UMMPerfusion plugin [[12](https://link.springer.com/protocol/10.1007/978-1-0716-0978-1_38#ref-CR12)] and the DICOM workstation OsiriX.

1. Open the dataset in the Osirix 4D-viewer 

2. OsiriX will check if the data selected are a 4D data set (3D spatial plus 1D temporal), however, sometimes this internal check fails. Therefore, an intermediate step might be necessary to load the data into the UMMPerfusion plugin. To do so, select the series in the database window. Press the Alt-Key and click the 2D-viewer’s icon at the same time. A window will open. Select/click on the 4D-viewer button, the series will appear within the 4D viewer, although it was not designed for it initially.

3. Start the plugin via the Osirix plugin menu 

![](https://media.springernature.com/lw685/springer-static/image/chp%3A10.1007%2F978-1-0716-0978-1_38/MediaObjects/468722_1_En_38_Fig2_HTML.png?as=webp)

Plugins → image filter → UMMPerfusion

4. Select algorithm from the tool bar 

![](https://media.springernature.com/lw685/springer-static/image/chp%3A10.1007%2F978-1-0716-0978-1_38/MediaObjects/468722_1_En_38_Fig3_HTML.png?as=webp)

5. Place a ROI on a clearly visible artery in order to receive an arterial input function.

6. For ensuring correct results all algorithms require an arterial input function (AIF). This function is defined by using the Osirix ROI-tool and by placing/designating a “region of interest” (ROI ) on the abdominal artery. An oval is used as a standard, however all ROI-tools offered by Osirix are supported by UMMPerfusion.

7.
Upon placing a ROI , a chart will appear on the right-hand side of the plugin window, depicting the arterial input function. The aif-color corresponds to the current ROI border color, whereas the vertical line, the base line will always be in red. When a ROI is created, it will be attached to the popup-menu. If several ROIs have been created within this dataset, the desired ROI has to be assigned to its determined position. If only one pixel shall be the source of the AIF, the ROI-Brush- Tool with the size of 1px is to be used in order to specify the smallest ROI possible.

![](https://media.springernature.com/lw685/springer-static/image/chp%3A10.1007%2F978-1-0716-0978-1_38/MediaObjects/468722_1_En_38_Fig4_HTML.png?as=webp)

8. Make sure that the desired ROI is selected in the popup menu called “Arterial.”

9. A good ROI selection can be recognized by a large peak on the chart to the right of the plugin-window.

10. Drag the baseline to a desired position or simply enter the value in the respective text field.

11. The length of baseline represents the number of images during a certain period of time that are used for signal normalization. For attaining correct results, the baseline should be chosen in a way that the tracer is not yet visible at that point of time. The easiest way to set the baseline is to drag the baseline with the mouse to its desired timeframe in the AIF-chart. The value can alternatively be inserted into the baseline textfield.

12. Set limits to the relevant scope by using the trim-sliders if necessary.

13. Before hitting the generate-button, there is the opportunity to activate the autosave-checkbox to automatically save the results and to generate a report.

14. The calculation begins after using the generate-button.

15. As a result, three new views/viewers are created in which the calculated data are presented. Each viewer shows one parametric map calculated by the deconvolution approach: blood flow (perfusion) in ml/100 ml/min, the blood volume (ml/100 ml) and the mean transit time (s).

![](https://media.springernature.com/lw685/springer-static/image/chp%3A10.1007%2F978-1-0716-0978-1_38/MediaObjects/468722_1_En_38_Fig6_HTML.png?as=webp)

16. If the autosave function has not been activated before using the generate button, it is still possible to save the results as well as the report after the calculation. In this case, use the export button next to the generate-button.