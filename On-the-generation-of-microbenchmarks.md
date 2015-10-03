Our current work consist on non-semantic preserving optimizations. These optimizations can be usefull when the data output admits somee degree of aproximation.
I order to test if our optimizations actually runs faster, we generate benchmarks automatically for the code being transformed. We use the environment provided by the unit tests of the project as base for these generated benchmarks.

The generation process goes as follows:

1. We detect all variables being used by the snippet.

2. All variables not being declared inside the snippet are mark as *input*

3. We instrument the original code to record the value of all *inputs* variables just before and after the execution of the snippet and store the values in file.

4. We generate a benchmark containing a setup method with Level.Trial that loads all the *input* values from file. 

5. *Inputs* being modified during the benchmark run are restored in the begining of the benchmark.

6. A unit test is created to ensure that the benchmarked code is producing the same results than the original code


## Example of a generated benchmark 

	@State(Scope.Thread)
	public class com_jsyn_data_HammingWindow_26_ORIGINAL {

		static final String INPUT_ROOT_FOLDER = "/DATA/DIVERSE/logs/input-data";
		static final String INPUT_DATA_FILE = "com-jsyn-data-HammingWindow-26";

		public int i;
		public int length;
		public double[] data;
		public double alpha;
		public double beta;
		public double scaler;

		@Setup(Level.Trial)
		public void setup() {
			try {
				DataInputStream s = Loader.getStream(INPUT_ROOT_FOLDER, INPUT_DATA_FILE);

				length = Loader.readint(s);
				data = Loader.readArraydouble(s);
				alpha = Loader.readdouble(s);
				beta = Loader.readdouble(s);
				scaler = Loader.readdouble(s);

				s.close();
			} catch (Exception e) {
				throw new RuntimeException(e);
			}
		}

		@Benchmark
		public void doBenchmark() {
			for (int i = 0; i < length; i++) {
				data[i] = alpha - (beta * (java.lang.Math.cos((i * scaler))));
			}
		}
	}

## Example of the generated unit test for this benchmark:

    package fr.inria.diverse.perfbench;
    
    import org.junit.Test;

    import java.io.DataInputStream;

    import static junit.framework.TestCase.assertEquals;

    public class com_jsyn_data_HammingWindow_26Test {

        static final String INPUT_ROOT_FOLDER = "/DATA/DIVERSE/logs/output-data";
        static final String INPUT_DATA_FILE = "com-jsyn-data-HammingWindow-26";
        
        @Test
        public void testOriginal() {
            com_jsyn_data_HammingWindow_26_ORIGINAL benchmark =
                new com_jsyn_data_HammingWindow_26_ORIGINAL();
            benchmark.setup();
            benchmark.doBenchmark();

            DataInputStream s = Loader.getStream(INPUT_ROOT_FOLDER, INPUT_DATA_FILE);
            int length = Loader.readint(s);
            double[] data = Loader.readArraydouble(s);
            double alpha = Loader.readdouble(s);
            double beta = Loader.readdouble(s);
            double scaler = Loader.readdouble(s);
            assertEquals(benchmark.length, length);
            BencharkingAssertions.assertDoubleArrayEquals(benchmark.data, data);
            assertEquals(benchmark.alpha, alpha);
            assertEquals(benchmark.beta, beta);
            assertEquals(benchmark.scaler, scaler);
            
        }
    }


### Limitations:
1. Snippets something else than primitive types variables, their classes counterparts and collections, are **NOT** benchmarked.  
2. Snippets containing a dynamic method call to something else than a java.lang.collection class are **NOT** benchmarked.

### Discussion
1. We must trust that the unit test are properly describing the correct functioning of the code. We cannot ensure that our optimizations will work (or not) in an scenario not provided by the tests. 

2. The JavaVMs are complex smart systems that optimize code in very clever ways. Since we want to test the code in isolation, we must be very carefull not to disable optimizations that would apply in production code, as well as prevent those that would not occur. As an instance, in the example given, loop unrolling is considered an aceptable optimization since it may ocurr on production code, while dead code elimination may not. We hope to detect weird cases using the generated unit tests.

3. Also the limitations of the generation.