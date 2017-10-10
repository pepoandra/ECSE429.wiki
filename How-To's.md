### Deriving what to test

This is my approach, take it or leave it, you do you 

1. Go to your assigned package of the [Apache Commons Collections](https://commons.apache.org/proper/commons-collections/javadocs/api-release/index.html)
2. On the left hand side you got 2 windows: **Packages** and **All Classes**
3. Open up in different tabs each of the packages and classes that relate to your section
4. For each one make a bullet list of _To Test_ and _Not To Test_ which
5. Copy paste all the classes of the package or all the methods of the class and place them into the sections from last point
6. In the case of Package Set I copy paste the following 
 ![](https://i.imgur.com/7SRS3lk.png)
7. In the case of the Class SetUtiles I copy paste the following 
 ![](https://i.imgur.com/HcpcRfK.png)
7. Just add a one liner to each class explaining **Why** or **Why Not** you will test it. ONE LINER, not hard man
8. If you have a class like SortedNavigableSet which implements SortedSet and NavigableSet, there's no point on testing that thing
9. Post that txt document with in the wiki
10. One unit test .java file per class 
11. For the general class test the basic methods (i.e. for set I test Union, intersection,....)
12. For each special class no point in testing the basic methods, its implemented through the interface of the parent class. Just test the specialized methods. (i.e. for SortedSet test that the sunofabish is sorted after each insert)
13. If you have trouble setting up Gradle to bad so sad.
14. jk jk just pull the repo, import the graddle project and it will build. Its already been tested in 2 computers
