
 The COIN-OR Cut Generation Library (`Cgl`) is a collection of cut generators that can be used with other COIN-OR packages that make use of cuts, such as, among others, the linear solver `Clp` or the mixed integer linear programming solvers `Cbc` or `BCP`. 

*Current Release: ![](htdocs:Cgl-latest-release.png)*

*Current Stable Version: ![](htdocs:Cgl-latest-stable.png)*

`Cgl` is written in C++ and is released as open source code under the [Eclipse Public License (EPL)](http://www.opensource.org/licenses/eclipse-1.0).  It is available from the [COIN-OR initiative](http://www.coin-or.org/).  

Each cut generator is in a separate directory with its own maintainer. All generators are combined in one library when `Cgl` is compiled.


Available generators with link to their Wiki page are listed below:

 * Combinatorial cuts:
   * CglAllDifferent
   * CglClique 
   * CglKnapsackCover 
   * CglOddHole
   * CglZeroHalf

 * Flow cover cuts:
   * CglFlowCover

 * Gomory cuts and variants:
   * CglGomory
   * CglGMI
   * CglRedSplit
   * CglRedSplit2

 * Lift-and-project cuts:
   * CglLiftAndProject 
   * [wiki:CglLandP]     

 * Mixed integer rounding cuts and variants:
   * CglMixedIntegerRounding
   * [wiki:CglMixedIntegerRounding2]
   * CglTwomir
   * CglResidualCapacity

 * Strengthening:
   * CglDuplicateRow 
   * CglPreprocess
   * CglProbing 
   * CglSimpleRounding 

----------


## Precompiled Libraries and Executables

If you want to obtain precompiled binaries (executables and libraries), please go to the [COIN-OR binaries site](http://www.coin-or.org/download/binary).
A binary distribution of `Cgl` is available only for some (common) platforms. The most up to date version will come bundled with the [CoinAll distribution](http://www.coin-or.org/download/binary/CoinAll)

------------


## Download and Installation Instructions

For Unix-like systems (Unix, Linux, MacOS X, Cygwin, MSys), the  [quick download and installation guide](https://projects.coin-or.org/BuildTools/wiki/downloadUnix) works in most cases if you don't have particular requirements.

For MS Visual Studio (MSVC), the [MSVisualStudio project wiki](https://projects.coin-or.org/MSVisualStudio) gives information on which projects provide MSVC project files and how they can be used.

For more detailed instructions, go to the [CoinHelp page](https://projects.coin-or.org/BuildTools/wiki/).

----------


## Included Projects

If you download the `Cgl` package, you get [these](https://projects.coin-or.org/Cgl/browser/stable/0.58/Dependencies?format=raw) additional projects.

---------


## Project Links

 *  Help with COIN-OR: [CoinHelp page](https://projects.coin-or.org/BuildTools/wiki/).
 * [Cgl FAQs](./CglFAQs).
 * [Cgl html documentation](http://www.coin-or.org/Doxygen/Cgl/index.html)
 * `Cgl` mailing lists:
   * For general questions: [Cgl mailing list](http://list.coin-or.org/mailman/listinfo/cgl).
   * For tickets: [Cgl-tickets mailing list](http://list.coin-or.org/mailman/listinfo/cgl-tickets).
   * For `Cgl`-subproject managers: [Cgl-managers mailing list](http://list.coin-or.org/mailman/listinfo/cgl-managers).
 * Reporting bugs:
   * For download and installation: Go to the [WikiStart BuildTools Trac page] and post a new ticket. Follow these [instructions](http://www.coin-or.org/faqs.html#q10).
   * For a `Cgl` Bug: Post a new ticket. Follow these [instructions](http://www.coin-or.org/faqs.html#q10).
 * [Papers/Presentations related to Cgl](./Papers)
 * [COIN-OR home page](http://www.coin-or.org/)
 * [Information for Cgl subproject managers](./infoSpm)

----------

## Wish List

Is there an improvement to CGL that you need? A frustration with the current design you want fixed? A neat idea you'd like to throw out? Add your wish to the list below. Or better yet, contribute your implementation that addresses one of the items below. 

 * Have a standard interface to all cut generators <wisher: Francois Margot, June, 2006>
 * Interface needs to re-thought. Instead of the solver interface, pass in (1) what the instance is, and (2) what the solution is. Please separate those two things.  If the cut needs more information, make that an optional parameter. <wisher: Jeff Linderoth, July 18, 2006>
 * All cut generators use the same value for infinity <wisher: Cindy Phillips, July 18, 2006>
 * A design for interrogating the problem once up front (e.g., building implication tables), caching the information for use later on. <wisher: Robin Lougee and many others, July 18, 2006>
 * Numerical stability of all cut generators <wisher: Francois Margot, July 19, 2006>
   * Francois -- which cuts have you experienced issues with? Robin
 * Make [CGL independent of OSI](./CglOsiDep). See cgl list [Nov 13, 2006 post from Matt Galati](http://list.coin-or.org/pipermail/cgl/2006-November/000018.html). 
 * what's yours?

-------------

_Note that these project web pages are based on Wiki, which allows users to modify the content to correct typos, add information, or share their experience and tips with other users.  You are welcome to contribute to these project web pages.  To edit these pages or submit a ticket you must first [register and login](http://www.coin-or.org/usingTrac.html)._