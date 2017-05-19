:imagesdir: resimler

# Hierarchical Optimization for Pose Graphs  Kurulum Dokümantasyonu


== Hog-Man Nedir?

HOG-Man kısıtlama ağı için bir optimizasyon yaklaşımıdır. Uygulanan, oldukça etkili bir hata minimizasyon prosedürü sağlar. HOG-Man'ın 2D ve 3D versiyonu vardır.

== Telif Hakkı ve Lisans Bilgileri

HOG-Man, GNU Lesser General Public License 3.0 kapsamında lisanslanmıştır. Temel algoritmanın parçası olmayan graph_viewer, GNU Genel Kamu Lisansı 3.0 ile lisanslanmıştır.

=== Harici Yazılım

  EXTERNAL klasöründe bulunan yazılımlar :
  http://www.cise.ufl.edu/research/sparse/CSparse/
  http://www.libqglviewer.com/
  
=== Hızlı Kurulum Kılavuzu (Depo-repository- İle)


 $ svn co http://www.openslam.org/data/svn/hog-man
 
image::1.PNG[Login,700,1200,align="center"]
 
 $ cd hog-man/trunk/
 $ bash               # if not already running
 
image::2.PNG[Login,700,1200,align="center"]
 
 $ source setlibpath
 
image::3.PNG[Login,700,1200,align="center"]
 
 $ ./configure
 
image::4.PNG[Login,700,1200,align="center"]

 $ make
 
image::5.PNG[Login,700,1200,align="center"]

Make işlemi, ikili dosyalar ./bin içerisindeyken trunk / lib'de paylaşılan nesneler kümesi üretir. İkili dosyaları yürütürken LD_LIBRARY_PATH ortam değişkeninin trunk / lib / dizinine doğru şekilde işaret ettiğinden emin olun. 
Genellikle trunk/ içinde setlibpath komutu ,şu şekilde verilir:
       giorgio@brixx:~/hog-man/trunk$ source setlibpath
	   
=== Kurulum Kılavuzu HOG-Man (2D)

  kullanımı: hogman2d [options] <graph_file>

2B veri kümesini artımlı olarak işleme::
bin/hogman2d file.graph
Optimize Edici'nin geçerli durumunu görselleştirmek için gnuplot'u kullanabilirsiniz. Ayrıca, grafiğin durumunu bir dosyaya kaydetmiş oluruz. +

  bin/hogman2d -o file-incrementally.graph -gnuout file.graph | gnuplot



Bir 2D veri kümesinin toplu optimizasyonu::
Bir veri kümesini çevrimdışı çalıştırmak için +

 bin/hogman2d -gnuout -batch -chol file-incrementally.graph | gnuplot
 
=== HOG-Man (3D)

 $ bin/hogman3d -h

 kullanımı: hogman3d [options] <graph_file>

Artan biçimde bir 3B veri kümesini işleme::

bin/hogman3d file.graph

Optimize Edicinin geçerli durumunu görselleştirmek için graph_viewer kullanabilirsiniz. Ayrıca, grafın durumunu bir dosyaya kayıt edilebilirsiniz.

 bin/hogman3d -o file-incrementally.graph -guiout file.graph | bin/graph_viewer

Bir 3B veri kümesinin toplu optimizasyonu::
Bir veri kümesini çevrimdışı çalıştırmak için;

 bin/hogman3d -guiout -batch -chol file-incrementally.graph | bin/graph_viewer
 
 
 120201022 Mustafa Caner KOCADAĞ::
 130201041 Mehmet Furkan BAYRAKTAR::
 130201043 Deniz VURAL::
 130201023 Burak CİVELEK::
 