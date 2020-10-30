A monotonic Queue is a data structure the elements from the front to the end is strictly either increasing or decreasing

### `#Base code`

 class MonotonicQueue {

    // Add n to end of queue

   void push(int n);

   // return max value in current queuq

   int max();

    // if n is first value remove it

   void pop(int n);

}
***

#Implementation

public class MonotonicQueue
	{
		public static LinkedList<int> list = new LinkedList<int>();
		
		public void Push(int n)
		{
			while(list.Count>0 && list.Last.Value < n)
			{
				list.RemoveLast();
			}
			list.AddLast(n);
		}

		public int Max()
		{
			return list.First.Value;
		}

		public void Pop(int n)
		{
			if(list.First.Value==n)
				list.RemoveFirst();
		}
	}