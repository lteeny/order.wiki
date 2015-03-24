Welcome to the order wiki!
#前端接口
##1、关于FullCalendar日历接口说明
###1.1 输入事件events
接口名：getDateUserOrderInfo(startDate, endDate)

接口说明：获取指定日期的用户报名信息

参数说明：

startDate开始日期
endDate结束日期

使用示例：getDateUserOrderInfo?startData=2015-03-01&endDate=2015-03-31

接口返回json数组:{object,object,...}

object属性说明:

        sid: 1,  
		uid: 1,  
		title: 'Daily Scrum meeting',   当前事件显示标题  
		start: evtstart,  开始日期Date类型
		end: evtend,   结束日期Date类型
		fullname: 'terry li',  
		confname: 'Meeting 1',  
		confshortname: 'M1',  
		confcolor: '#ff3f3f',  
		confid: 'test1',  
		allDay: false,  
		topic: 'Daily Scrum meeting',
		description : 'Daily Scrum meeting',  
		id: 1