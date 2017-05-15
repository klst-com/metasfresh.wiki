Die Änderungegen werden einfach durchnummeriert: patch-1, patch-2, ...

Das ergibt die branch Namen. Allerdings weiss ich vorab nicht, welche Änderungen (pull requests) in die metas-repos als [[Contributes]] aufgenommen werden. Und welche abgelehnt werden - [[Declined]] patches.

Das klst-com/metasfresh wird also ein metas/metasfresh + die abgelehnten patches.

Zumächst versuche ich die patch Liste hier zu führen (bis es ein besseres Verfahren) gibt:

1. [[Declined]] : COM-api als dependency maven pom.xml 
1. [[Contributes]] : [eclipse launch to migrate the db](https://github.com/metasfresh/metasfresh/issues/690)
1. [[Declined]] : Nutzung von openTRANS api im metasfresh-Umfeld 
1. [[Declined]]+stale : [RUN_metasfresh.bat als Alternative zu 1](https://github.com/metasfresh/metasfresh/pull/953)
1. [[Contributes]] : [swingUI: provide lib-dirs to access user jars and dlls at runtime](https://github.com/metasfresh/metasfresh/issues/695) - Nachfolger von 4 aber in repo metasfresh-dist
1. [[Contributes]] : add /.metadata and /.recommenders to .gitignore
