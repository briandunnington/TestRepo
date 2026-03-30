# TestRepo
Used to test Github automation

﻿
 using System.Collections.Concurrent;
 
 var queue = new PriorityTaskQueue();
 queue.Enqueue("Send welcome email", priority: 3);
 queue.Enqueue("Process payment", priority: 1);
 queue.Enqueue("Update analytics", priority: 5);
 queue.Enqueue("Resize profile image", priority: 2);
 
 Console.WriteLine("Processing tasks by priority:\n");
 while (queue.TryDequeue(out var task))
 {
     Console.WriteLine($"  [{task.Priority}] {task.Name}");
     await Task.Delay(300);
 }
 Console.WriteLine("\nAll tasks complete.");
 
 public record TaskItem(string Name, int Priority);
 
 public class PriorityTaskQueue
 {
     private readonly ConcurrentDictionary<int, ConcurrentQueue<TaskItem>> buckets = new();
 
     public void Enqueue(string name, int priority)
     {
         var queue = buckets.GetOrAdd(priority, _ => new ConcurrentQueue<TaskItem>());
         queue.Enqueue(new TaskItem(name, priority));
     }
 
     public bool TryDequeue(out TaskItem? task)
     {
         foreach (var key in buckets.Keys.Order())
         {
             if (buckets.TryGetValue(key, out var queue) && queue.TryDequeue(out task))
                 return true;
         }
         task = null;
         return false;
     }
 }
