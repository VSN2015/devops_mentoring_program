Day 22: Swarm concepts

- Swarm
  - Là 1 chế độ quản lý cụm (cluster), native của Docker. Dùng để kết hợp nhiều docker host lại với nhau, gọi là nodes. Nodes bao gồm các node đóng vai trò là manager và worker.

- Manager
  - Có thể nhiều manager nodes trong 1 cụm
  - Có tác dụng quản lý trạng thái của cụm, điều phối lịch trình - scheduling cho các service. Trong nhóm managers, thuật toán Raft sẽ chọn ra 1 Leader duy nhất để điều phối chính. Các managers khác còn lại sẽ đóng vai trò backup để đảm bào tính sẵn sàng cao - high availability
  - Cũng có thể chạy tasks/containers giống như worker (trừ khi cấu hình để cấm nó chạy workload)

- Worker
  - Có thể có nhiều worker nodes trong 1 cụm
  - Có thể được manager node để nâng lên thành bản backup của manager. Có tác dụng nhận các tasks và chạy các container được giao từ manager

- Service
  - Là định nghĩa (blueprint) về cách bạn muốn chạy container trên cụm swarm (bao gồm dùng image nào, mở port nào, số lượng replica, cấu hình mạng, volume, etc). Khi đưa service vào swarm, swarm sẽ tự động rải các container đó xuống các node (bao gôm cả manager và worker nodes (default))

- Task
  - 

- Replica