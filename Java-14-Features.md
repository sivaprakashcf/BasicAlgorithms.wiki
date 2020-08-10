-	More number of Java Enhancement Proposals (JEPs) released in J14 than J12&J13 together – 16 

1.	instanceOf, removed the need for the casting again 

2.	Non-Volatile Mapped Byte Buffers
o	NIO – load portions of file data into Virtual memory - then new enhancement has been introduced called Path
o	NIO - Path is the interface that replaces java.io.File class as the representation of a file or a directory when we work in Java NIO.
o	Now,  Java 14 has done enhancement in MappedByteBuffer to load the portion of file data in non-volatile memory (NVM) 
o	? For FileChannel – such feature was already there ?

3.	Null pointer exception improvements
o	Cannot read field 'c' because 'a.b' is null.

4.	<pre><code>Switch 
        case MONDAY, FRIDAY, SUNDAY -> System.out.println(6);
	case MONDAY, FRIDAY, SUNDAY -> 6;
	//allow labels
	case  1 -> "A";</pre></code>

5.	Packaging tool - jpackage 
o	Bundles platform specific files as native ones 
o	.msi, .exe for Windows , deb, rpm for linux

6.	NUMA-Aware Memory Allocation for G1
o	Non-uniform memory access (NUMA) is a way of configuring cluster of microprocessor into a multiprocessing system, so that memory can be shared locally and performance can be improved and the system's ability extended.
o	G1's heap is organized as a collection of fixed-size regions. 
A region is typically a set of physical pages
Although when using large pages (via -XX:+UseLargePages) several regions may make up a single physical page.
o	If the +XX:+UseNUMA option is specified then, when the JVM is initialized, the regions will be evenly spread across the total number of available NUMA nodes.

7.	Record – compact syntax
o	record Point(int x, int y) { }

8.	CMS removed 
XX:+UseConcMarkSweepGC option – gives u support removed 

9.	ZGC for MacOS
10.	ZGC for Windows 
11.	Deprecation of some other Old GCs also
12.	Text blocks -  “””   text block “”” 
13.	Foreign memory Access API 
o	Many popular Java libraries and programs have access to foreign memory, such as Ignite, MapDB, Memcached.
o	In doing so, they can avoid the cost and unpredictability associated with garbage collection
o	New Java API - MemorySegment, MemoryAddress and MemoryLayout.



