`<?php
class Model_Vk {

	private $access_token;
	private $url = "https://api.vk.com/method/";

	/**
	 * Конструктор
	 */
	public function __construct($access_token) {
		$this->access_token = $access_token;
	}

	/**
	 * Делает запрос к Api VK
	 * @param $method
	 * @param $params
	 */
	public function method($method, $params = null) {
		global $response;
		$p = "";
		if( $params && is_array($params) ) {
			foreach($params as $key => $param) {
				$p .= ($p == "" ? "" : "&") . $key . "=" . urlencode($param);
			}
		}
		$response = file_get_contents($this->url . $method . "?" . ($p ? $p . "&" : "") . "access_token=" . $this->access_token);
		return $response;
		return false;
	}
}`