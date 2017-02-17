实现省市区三级联动的选择控件，基于XML的数据解析，和自定义的控件实现。
整体效果如下：

![效果图](http://img.blog.csdn.net/20141127182555625?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvd3VsaWFuZ2h1YW4=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

在此之前，需要准备的省市区数据，本Demo所用的数据格式如下：
<root>
  <province name="安徽省">
    <city name="安庆市">
      <district name="枞阳县" zipcode="246000" />
      <district name="大观区" zipcode="246000" />
      <district name="怀宁县" zipcode="246000" />
      <district name="潜山县" zipcode="246000" />
      <district name="宿松县" zipcode="246000" />
      <district name="太湖县" zipcode="246000" />
      <district name="桐城市" zipcode="246000" />
      <district name="望江县" zipcode="246000" />
      <district name="宜秀区" zipcode="246000" />
      <district name="迎江区" zipcode="246000" />
      <district name="岳西县" zipcode="246000" />
      <district name="其他" zipcode="246000" />
    </city>
    .
    .
    .
  </province>
</root>

本项目提供了一份较为完整的，国内所有省市区的三级数据，具体见project的代码，Assets目录下的province_data.xml文件。
您可以自己来定制数据格式，配置xml和对应的解析代码。

xml文件即Assets/province_data.xml文件，

解析代码见BaseActivity.java中的initProvinceDatas()方法，常见的XML解析器分别为DOM解析器、SAX解析器和PULL解析器, 本Demo中使用的是XML的SAX解析方式，因为其解析速度快和占用内存小的优势。

自定义控件WheelView，负责滚动视图的呈现，大家有空也可以研究一下。
