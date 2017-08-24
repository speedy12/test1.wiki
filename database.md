`namespace api;


trait Database
{

    public static function getInstance() : \PDO{
        
       	$dbh = new \PDO('mysql:host=localhost;dbname=5204_Summative','admin', '');

		
	   	// $dbh = new \PDO('mysql:host='.$host.';dbname='.$database, $user, $password);
	   	return $dbh;

    }

}`