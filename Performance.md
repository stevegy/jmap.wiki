Performance Test Result
There is a testing result from jmeter
The Login page has been called 1,000 times and test the bottle-neck.

Hot Spots - Method	Self time [%]	Self time	Invocations
org.apache.tomcat.util.net.JIoEndpoint$SocketProcessor?.run()	71.05%	11848.495 ms	1000
net.javaonrails.webnav.jmap.controller.ControllerBase?.render(String)	23.56%	3928.665 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.createBean(net.javaonrails.webnav.jmap.controller.CreateBean?, net.javaonrails.webnav.jmap.controller.ControllerBase?)	1.84%	307.553 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.processRequest(javax.servlet.http.HttpServletRequest?, javax.servlet.http.HttpServletResponse?)	0.75%	125.1 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.&lt;clinit&gt;	0.68%	113.589 ms	1
net.javaonrails.webnav.jmap.servlet.JMapServlet.normalizeName(String)	0.68%	112.626 ms	2000
net.javaonrails.webnav.jmap.controller.BasicBean?.initFormValues(net.javaonrails.webnav.jmap.controller.ControllerBase?)	0.51%	85.487 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.initJMap()	0.46%	76.737 ms	1
net.javaonrails.webnav.jmap.servlet.JMapServlet.createBean(net.javaonrails.webnav.jmap.controller.ControllerBase?, String)	0.13%	21.864 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.getAction(javax.servlet.http.HttpServletRequest?)	0.07%	11.438 ms	1000
net.javaonrails.webnav.test.controller.Main.Login()	0.05%	8.18 ms	1000
net.javaonrails.webnav.test.controller.Main.init()	0.04%	6.998 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.getBeanClassName(net.javaonrails.webnav.jmap.controller.ControllerBase?, String)	0.04%	6.425 ms	2000
net.javaonrails.webnav.jmap.controller.ControllerBase?.getFormAction()	0.03%	4.975 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.findControllerClassName(String)	0.02%	3.286 ms	1000
net.javaonrails.webnav.jmap.controller.BasicBean?.validateFormMap(java.util.Map)	0.02%	3.211 ms	1000
net.javaonrails.webnav.jmap.servlet.JMapServlet.doGet(javax.servlet.http.HttpServletRequest?, javax.servlet.http.HttpServletResponse?)	0.01%	2.473 ms	1000
net.javaonrails.webnav.test.controller.Main.&lt;init&gt;()	0.01%	1.998 ms	1000
net.javaonrails.webnav.test.bean.main.Login.&lt;init&gt;()	0.01%	1.941 ms	1000
net.javaonrails.webnav.test.bean.main.Login.initFormValues(net.javaonrails.webnav.jmap.controller.ControllerBase?)	0.01%	1.855 ms	1000
net.javaonrails.webnav.jmap.controller.BasicBean?.getFormattedErrorMessage()	0.01%	1.761 ms	1000
net.javaonrails.webnav.jmap.controller.ControllerBase?.&lt;init&gt;()	0.01%	1.146 ms	1000
net.javaonrails.webnav.jmap.controller.BasicBean?.&lt;init&gt;()	0.01%	1.1 ms	1000
net.javaonrails.webnav.jmap.controller.ControllerBase?.&lt;clinit&gt;	0.00%	0.207 ms	1
net.javaonrails.webnav.jmap.controller.BasicBean?.&lt;clinit&gt;	0.00%	0.194 ms	1
net.javaonrails.webnav.jmap.servlet.JMapServlet.init(javax.servlet.ServletConfig?)	0.00%	0.066 ms	1
net.javaonrails.webnav.jmap.servlet.JMapServlet.&lt;init&gt;()	0.00%	0.027 ms	1
