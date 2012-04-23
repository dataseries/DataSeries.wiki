[[(back to user guide)|Dataseries user guide]]

One of the most common uses of dataseries is to perform an analysis over some existing data file.  Most analysis work on a single [[extent type|Defining types]], although more sophisticated ones like nfsdsanalysis will join multiple extent types together to compute an analysis.  Usually to analyze a single extent type, you would start by running [[dstypes2cxx]] _input.ds_; then edit the resulting output.

# Overview

There are two key concepts in the C++ API provided by DataSeries. The first is that of an _ExtentSeries_, which is an iterator over the rows in at least one extent-type-compatible extent.  When reading a file, the ExtentSeries is initialized with the extent, each row is iterated over, and then the series is reset to use the next extent. The second key concept is that of a _module_, which encapsulates the bulk processing of extents.  A module will take in an extent, iterate over the rows of that extent using the ExtentSeries, and then pass the extent on to the next module.

The row analysis module abstracts out the use of series and extents and provides users with a simple, virtual processRow() function that is called once per row.  If your analysis is extremely simple, for example just adding up a column, then you may want to directly implement the getExtent() function to remove the cost of the per-row virtual function call.  

Most programs will use a SequenceModule to build the sequence of analysis modules so that they can all run in a single pass over a file.  For example, both the nfsdsanalysis and lsfdsanalysis programs take arguments to dynamically determine the modules that will execute during processing. 

# TODO: better examples, the one below works, but uses a number of deprecated features.

# Example with Block I/O traces.

For example, if you run `dstypes2cxx $PROJECTS/DataSeries/check-data/h03126.ds-littleend`, and edit it to remove most of the fields that you don't need.  You could end up with a program like the following, which is a subset of the program used in the technical report section "Comparison with CSV, MySQL."

```
// RowAnalysisModule handles the details of getting each extent and iterating over the rows using
// the ExtentSeries series.

#include <boost/foreach.hpp>
#include <boost/format.hpp>

#include <Lintel/Stats.hpp>

#include <DataSeries/RowAnalysisModule.hpp>
#include <DataSeries/TypeIndexModule.hpp>

class LatencyAnalysis : public RowAnalysisModule {
public:
    // The fields we will access in each row.  In the real implementation, the field names are
    // constructor arguments so that the module can operate on any fields of the appropriate type.
    LatencyAnalysis(DataSeriesModule &source) : 
        RowAnalysisModule(source), 
        start(series, "enter_driver", DoubleField::flag_allownonzerobase), 
        end(series, "leave_driver", DoubleField::flag_allownonzerobase),
        group(series, "logical_volume_number")
    { }

    // Hash table for group-by operation
    typedef HashMap<int32_t, Stats *> mytableT;
    mytableT mystats;

    // This function is called for each row
    virtual void processRow() {
        // Stats class provides simple statistics val method returns a field value
        Stats *stat = mystats[group.val()];
        if (stat == NULL) {
            mystats[group.val()] = stat = new Stats();
        }
        stat->add(end.val() - start.val());
    }

    virtual void printResult() {
        std::cout << "lvol_num, mean, stddev\n";
        for(mytableT::iterator i = mystats.begin(); i != mystats.end(); ++i) {
            std::cout << boost::format("%d, %.6g, %.6g\n") % i->first % i->second->mean() 
                % i->second->stddev();
        }
    }

private:
    DoubleField start, end;
    Int32Field group;
};

int main(int argc, char *argv[]) {
    // This defines the type of extents we want to process. We handle SRT-V7 I/O traces.
    // Note this input file uses the old space including naming convention which is no longer
    // recommended.
    TypeIndexModule source("I/O trace: SRT-V7");

    // Add in all the files to the source module.
    for(int i=1; i<argc; ++i) {
        source.addSource(argv[i]);
    }

    LatencyAnalysis analysis(source);

    // Read all extents, delete after processing.
    analysis.getAndDeleteShared();
    
    analysis.printResult();
    return 0;
}
```

You can then compile that program: `g++ /tmp/foo.cc -I$BUILD_OPT/include `pkg-config --cflags libxml-2.0` -L$BUILD_OPT/lib -lDataSeries`
And then you can run it: `LD_LIBRARY_PATH=$BUILD_OPT/lib ./a.out $PROJECTS/DataSeries/check-data/h03126.ds-littleend`

Note that if you have [[installed from binary packages|Installing from binary packages]], you can leave off the -I and -L bits, but will have to download the source to get the sample input file.
