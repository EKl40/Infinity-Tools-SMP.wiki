As noted on the [ installation page](./Installation), both **[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/)** and **[JSplitter](https://foobar2000.ru/forum/viewtopic.php?t=6378)** components are compatible.

A few notes about these components:
* Both SMP and JSplitter supports x86 and x64 architectures.
  * SMP x86 (foobar2000 v2.x): [GitHub](https://github.com/marc2k3/spider-monkey-panel-x86) or [Hydrogenaudio forum](https://hydrogenaudio.org/index.php/topic,116669.new.html#new)
  * SMP x64 (foobar2000 v2.x): [GitHub](https://github.com/marc2k3/spider-monkey-panel-x64) or [Hydrogenaudio forum](https://hydrogenaudio.org/index.php/topic,116669.new.html#new)
  * SMP x86 (foobar2000 v1.6.x): [GitHub](https://github.com/regorxxx/foobar2000-assets/raw/main/Spider%20Monkey%20Panel/foo_spider_monkey_panel-v1.6.1-mod.fb2k-component)
  * JSplitter x86 (foobar2000 v1.6.x & v2.x) or x64 (foobar2000 v2.x): [foobar2000.club](https://foobar2000.club/forum/viewtopic.php?t=6378) or [Hydrogenaudio forum](https://hydrogenaud.io/index.php/topic,126743.0.html)
* To simplify, JSplitter can be considered a component merging a Splitter element + SMP panel within the same UI panel. As splitter, it may contain multiple child panels. People with some kind of JS knowledge or advanced UI needs will surely prefer tinkering with JSplitter.
* In SMP there is only a panel/window per 'script host'. 
* In JSplitter there is a 'background panel' which can host a script file/package. And also may contain multiple floating windows within it (usually hosting other kind of panels, but it's also possible to have multiple JSplitter windows recursively added as shown below).

![image](https://github.com/user-attachments/assets/c6fa2db5-c7f1-4aa3-a055-cce53f786920)
* All existing SMP scripts until 2024 are 100% compatible with both components. JSplitter introduces a few new methods which has not been used by devs at the moment, but some kind of compatibility layer or feature check instead of crashing is a reasonable expectation if this changes.
* Both may be installed and actively used at the same time on a foobar2000 instance. This also applies to any other JS component, like JSP3.
* JSplitter uses a more modern JS engine than SMP so some performance improvements may be expected.
* Installation steps and paths are exactly the same on both components.
* Each one has its own settings at the advanced preferences window, its own package repository, etc.

![image](https://github.com/user-attachments/assets/9c7adff6-e255-4b92-9429-dff61cbce75d)
* Panel's properties from both components are interchangeable. i.e. They can be exported and/or imported in both of them. This may be used to create backups or to transition from one component to the other -when replacing panels- without losing any setting.

![image](https://github.com/user-attachments/assets/53cb28c4-e40f-4d29-a9f9-121db37f2431)