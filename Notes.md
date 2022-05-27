NavigationLimitMinimumDate
NavigationLimitMaximumDate
NavigationLimitMinimumLoopDate
NavigationLimitMaximumLoopDate
Replace Minimum and Maximum with LowerBound and UpperBound
Decouple DayRange from InvalidDates


public interface ICalendarDay
{
	DateTime? DateTime;
}

public class CalendarCell
{
    ICalendarSharedData SharedData;
	ICalendarDay  Data;
}


public class EventList : ICalendarDay
{
	public ObservableCollection<Event> TodayEvents { get; } = new();
}




public class MyEventsViewModel : BaseViewModel
{
	public ObservableCollection<Event> Events { get; } = new();
	public ICalendarDayResolver DayResolver { get; set; } = new() { Events = Events};
}


public class EventDayResolver : ICalendarDayResolver<EventDay>
{
	public ObservableCollection<Event> Events { get; }
	public EventDay ResolveDate(DateTime Date)
	{
	    return new EventDay() { TodayEvents = new ObservableRangeCollection(Events.Where(x => x.DateTime.Date == Date.Date)) };
	}
	public List<EventDay> ResolveDates(List<DateTime> Dates)
	{
		List<EventDay> EventDays = new();
		foreach (DateTime Date in Dates)
		{
			EventDays.Add(new EventDay() { TodayEvents = new ObservableRangeCollection(Events.Where(x => x.DateTime.Date == Date.Date)) });
		}
	}
}



<CalendarView NavigatedDate="{Binding NavigatedDate}" DayResolver="{Binding DayResolver}"/>

public partial class CalendarView<T> where T : ICalendarDay
{
	public ObservabelRangeCollection<T> Days { get; } = new()
	public ICalendarDayResolver<T> DayResolver { get; set; }
	public static readonly BindableProperty DaysProperty = BindableProperty.Create(nameof(Days));
}
public void UpdateDates()
{
	List<DateTime> Dates = Rows * DaysOfWeek.Count;
	Days.ReplaceRange(DayResolver.ResolveDates(Dates));
	
}