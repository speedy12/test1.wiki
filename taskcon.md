`<?php
    /**
     * Created by PhpStorm.
     * User: workstation
     * Date: 15.03.17
     * Time: 12:38
     */

    namespace api;


    use interfaces\ControllerInterface;

    class TaskController implements ControllerInterface
    {

        use Database;

        private $request;
        /** @var \PDO $db */
        private $db;

        public function run()
        {

            $this->request = array_merge($_GET, $_POST);
            $this->db = Database::getInstance();

            switch ($this->request["action"]) {

                case "create":
                    $item = new TaskItem();
                    $item->setTitle($_POST["message"]);
                    $item->setCompleted(0);
                    $item->setUserId($_SESSION["user_id"]);
                    $this->create($item);
                    break;

                case "delete":
                    $this->delete($_POST["id"]);
                    break;

                case "read":
                    return $this->read();
                    break;

                case "complete":
                    $this->complete($_POST["id"]);
                    break;
            }

            return null;

        }

        private function create(TaskItem $item = null)
        {
            // Todo: Implement create Task
            if(!is_null($item)) {
                $SQL = "INSERT INTO tasks (task_title,task_user_id) VALUES (:title, :user_id)";
                $stmt = $this->db->prepare($SQL);
                $stmt->execute([
                    ":user_id" => $_SESSION["user_id"],
                     ":title" => htmlentities($item->getTitle())
                ]);
            }

        }

        private function delete(Int $id = null)
        {
            // Todo: Implement delete Task by ID
            if(!is_null($id)) {
                $SQL = "DELETE FROM tasks WHERE task_user_id = :user_id AND task_id = :id";
                $stmt = $this->db->prepare($SQL);
                $stmt->execute([
                    ":user_id" => $_SESSION["user_id"],
                    ":id" => $id
                ]);
            }
        }

        private function complete(Int $id = null)
        {
            // Todo : a task is completed if task_completed is set to 1
            if(!is_null($id)) {
                $SQL = "UPDATE tasks SET task_complete = 1 WHERE task_user_id = :user_id AND task_id = :id";
                $stmt = $this->db->prepare($SQL);
                $stmt->execute([
                    ":user_id" => $_SESSION["user_id"],
                    ":id" => $id
                ]);
            }
        }

        private function read(Int $id = null)
        {
            if (!is_null($id)) {

                // Todo: Select task by ID
                $SQL = "SELECT * FROM tasks WHERE task_complete = 0 AND task_user_id = :user_id AND task_id = :id";
                $stmt = $this->db->prepare($SQL);
                $stmt->execute([
                    ":user_id" => $_SESSION["user_id"],
                    ":id" => $id
                ]);
                 $res = $stmt->fetch(\PDO::FETCH_ASSOC);

            } else {
                $SQL = "SELECT * FROM tasks WHERE task_complete = 0 AND task_user_id = :user_id";
                $stmt = $this->db->prepare($SQL);
                $stmt->execute([
                    ":user_id" => $_SESSION["user_id"]
                ]);
                 $res = $stmt->fetchAll(\PDO::FETCH_ASSOC);
            }

            return $res;
        }

    }`