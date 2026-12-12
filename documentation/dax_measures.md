# DAX Measures -- Formula 1 Performance Analytics

## Overview

This document records the DAX measures visible in the Power BI Model
view screenshot supplied for the Formula 1 Performance Analytics
Dashboard (2014--2024).

The dashboard includes driver and constructor comparison measures,
alongside overall analytical measures.

> **Documentation note:** The screenshot shows measure names but not
> their DAX expressions. To avoid documenting invented formulas, the
> formula field for each measure is marked as **Not captured**. The
> formulas can be added later from Power BI Desktop.

## Measures inventory

### 1. General measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Placeholder             Placeholder measure;    Not captured
                          exact use not visible   

  Average Finish          Average finishing       Not captured
                          position; exact         
                          calculation and filter  
                          context not visible     
  -----------------------------------------------------------------------

### 2. Constructor comparison measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Constructor Finish      Difference in average   Not captured
  Difference              finishing position      
                          between the selected    
                          constructors;           
                          subtraction order not   
                          confirmed               

  Constructor Podiums     Difference in podium    Not captured
  Difference              counts between the      
                          selected constructors;  
                          subtraction order not   
                          confirmed               

  Constructor Points      Difference in points    Not captured
  Difference              between the selected    
                          constructors;           
                          subtraction order not   
                          confirmed               

  Constructor Wins        Difference in wins      Not captured
  Difference              between the selected    
                          constructors;           
                          subtraction order not   
                          confirmed               
  -----------------------------------------------------------------------

### 3. Driver A measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Driver A Average Finish Average finishing       Not captured
                          position for Driver A   

  Driver A Podiums        Podium count for Driver Not captured
                          A                       

  Driver A Points         Points for Driver A     Not captured

  Driver A Wins           Win count for Driver A  Not captured
  -----------------------------------------------------------------------

### 4. Driver B measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Driver B Average Finish Average finishing       Not captured
                          position for Driver B   

  Driver B Podiums        Podium count for Driver Not captured
                          B                       

  Driver B Points         Points for Driver B     Not captured

  Driver B Wins           Win count for Driver B  Not captured
  -----------------------------------------------------------------------

### 5. Constructor A measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Constructor A Average   Average finishing       Not captured
  Finish                  position for            
                          Constructor A           

  Constructor A Podiums   Podium count for        Not captured
                          Constructor A           

  Constructor A Points    Points for Constructor  Not captured
                          A                       

  Constructor A Wins      Win count for           Not captured
                          Constructor A           
  -----------------------------------------------------------------------

### 6. Constructor B measures

  -----------------------------------------------------------------------
  Measure                 Purpose indicated by    DAX formula
                          name                    
  ----------------------- ----------------------- -----------------------
  Constructor B Average   Average finishing       Not captured
  Finish                  position for            
                          Constructor B           

  Constructor B Podiums   Podium count for        Not captured
                          Constructor B           

  Constructor B Points    Points for Constructor  Not captured
                          B                       

  Constructor B Wins      Win count for           Not captured
                          Constructor B           
  -----------------------------------------------------------------------

## Summary

The screenshot contains **22 visible measure entries**:

-   2 general measures
-   4 constructor comparison measures
-   4 Driver A measures
-   4 Driver B measures
-   4 Constructor A measures
-   4 Constructor B measures

There may be additional measures below the scrollable portions of the
Model view tables. This inventory therefore represents the measures
visible in the supplied screenshot, not necessarily every measure in the
Power BI file.

## Related model tables visible in Model view

### Dimension tables

-   `Dim Season`
-   `Dim Driver`
-   `Dim Race`
-   `Dim Constructor`

### Fact tables

-   `Fact Results`
-   `Fact Qualifying`

### Measure and comparison tables

-   `Measures (2)`
-   `Driver A`
-   `Driver B`
-   `Constructor A`
-   `Constructor B`

## Notes for future completion

When the DAX expressions are available, update each **Not captured**
entry with the exact formula copied from Power BI Desktop. Also
document:

1.  The intended filter context (selected season, driver, constructor,
    or race).
2.  Whether finishing position excludes non-finishers or unclassified
    results.
3.  Whether podiums are counted as positions 1--3.
4.  Whether the constructor and driver differences are calculated as A
    minus B or B minus A.
5.  How blank values and ties are handled.

Do not assume these calculation rules from the measure names alone.
