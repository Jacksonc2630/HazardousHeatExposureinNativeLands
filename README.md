# Mapping Unequal Heat Exposure on Native Lands

Jackson Chen, Cascade Tuholske, and Robbie M. Parks

I wanted to know where a state average misses what is happening on Native lands. I led the computational analysis at NYC Spark Lab, matching climate estimates from 1982–2020 to territory boundaries. I also extracted and checked 21 annual WorldPop population rasters covering 2000–2020.

Of the 484 territories in the boundary data, 476 had a population estimate above zero. In 177 of those territories, the annual number of days above 28°C modeled maximum wet-bulb globe temperature increased over the study period. The maps describe exposure. They cannot tell us who became ill.

## Read the results

- [Figure 1](figures/wbgtmax/Figure_1.pdf) shows where hazardous heat was most frequent and how the rankings change when population is taken into account. One person exposed for one day contributes one person-day.
- [Figure 2](figures/wbgtmax/Figure_2.pdf) compares territories with surrounding states and shows how those gaps changed over time.
- [Analysis counts](figures/Statistics/stats.md) give the denominators behind the maps. The population extraction and the climate series cover different years.

## Follow the analysis

Start with the [boundary exploration notebook](code/data_exploration/b_00_native_land_explore.Rmd). The [preparation notebooks](code/data_prep/) process territory and state climate summaries. The [figure notebooks and state map script](code/data_exploration/) use those summaries to make the comparisons above.

To work locally, inspect the paths in [file_locations.R](file_locations/file_locations.R) and confirm the required source rasters are available. Run [create_folder_structure.R](create_folder_structure.R) from the repository root before rendering the notebooks. The first exploration notebook sets up the analysis environment.

The WBGT data and methodology build on Cascade Tuholske’s work. Dr. Robbie M. Parks mentored the research, and Lincole Jiang supported population raster extraction.
