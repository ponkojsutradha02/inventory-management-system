# inventory-management-system
An Inventory Management System for a grocery shop built with WordPress, including a basic SQL database structure for managing products, stock, and pricing.
All-in-One WP Migration
<?php
/**
 * Plugin Name: All-in-One WP Migration
 * Plugin URI: https://servmask.com/
 * Description: Migration tool for all your blog data. Import or Export your blog content with a single click.
 * Author: ServMask
 * Author URI: https://servmask.com/
 * Version: 6.77
 * Text Domain: all-in-one-wp-migration
 * Domain Path: /languages
 * Network: True
 *
 * Copyright (C) 2014-2018 ServMask Inc.
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <http://www.gnu.org/licenses/>.
 *
 * ███████╗███████╗██████╗ ██╗   ██╗███╗   ███╗ █████╗ ███████╗██╗  ██╗
 * ██╔════╝██╔════╝██╔══██╗██║   ██║████╗ ████║██╔══██╗██╔════╝██║ ██╔╝
 * ███████╗█████╗  ██████╔╝██║   ██║██╔████╔██║███████║███████╗█████╔╝
 * ╚════██║██╔══╝  ██╔══██╗╚██╗ ██╔╝██║╚██╔╝██║██╔══██║╚════██║██╔═██╗
 * ███████║███████╗██║  ██║ ╚████╔╝ ██║ ╚═╝ ██║██║  ██║███████║██║  ██╗
 * ╚══════╝╚══════╝╚═╝  ╚═╝  ╚═══╝  ╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝
 */

// Check SSL Mode
if ( isset( $_SERVER['HTTP_X_FORWARDED_PROTO'] ) && ( $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https' ) ) {
	$_SERVER['HTTPS'] = 'on';
}

// Plugin Basename
define( 'AI1WM_PLUGIN_BASENAME', basename( dirname( __FILE__ ) ) . '/' . basename( __FILE__ ) );

// Plugin Path
define( 'AI1WM_PATH', dirname( __FILE__ ) );

// Plugin Url
define( 'AI1WM_URL', plugins_url( '', AI1WM_PLUGIN_BASENAME ) );

// Plugin Storage Url
define( 'AI1WM_STORAGE_URL', plugins_url( 'storage', AI1WM_PLUGIN_BASENAME ) );

// Plugin Backups Url
define( 'AI1WM_BACKUPS_URL', content_url( 'ai1wm-backups', AI1WM_PLUGIN_BASENAME ) );

// Themes Absolute Path
define( 'AI1WM_THEMES_PATH', get_theme_root() );

// Include constants
require_once dirname( __FILE__ ) . DIRECTORY_SEPARATOR . 'constants.php';

// Include deprecated
require_once dirname( __FILE__ ) . DIRECTORY_SEPARATOR . 'deprecated.php';

// Include functions
require_once dirname( __FILE__ ) . DIRECTORY_SEPARATOR . 'functions.php';

// Include exceptions
require_once dirname( __FILE__ ) . DIRECTORY_SEPARATOR . 'exceptions.php';

// Include loader
require_once dirname( __FILE__ ) . DIRECTORY_SEPARATOR . 'loader.php';

// =========================================================================
// = All app initialization is done in Ai1wm_Main_Controller __constructor =
// =========================================================================
$main_controller = new Ai1wm_Main_Controller();




TUM Inventory Management for WooCommerce 

<?php
/**
 * ATUM Inventory Management for WooCommerce
 *
 * @link                 https://stockmanagementlabs.com/
 * @package              Atum
 *
 * @wordpress-plugin
 * Plugin Name:          ATUM Inventory Management for WooCommerce
 * Requires Plugins:     woocommerce
 * Plugin URI:           https://stockmanagementlabs.com/
 * Description:          The ultimate stock management plugin for serious WooCommerce sellers
 * Version:              1.9.55
 * Author:               Stock Management Labs™
 * Author URI:           https://stockmanagementlabs.com/
 * Contributors:         BE REBEL - https://berebel.studio
 * Requires at least:    5.9
 * Tested up to:         6.9.4
 * Requires PHP:         7.4
 * WC requires at least: 5.0
 * WC tested up to:      10.6.1
 * Text Domain:          atum-stock-manager-for-woocommerce
 * Domain Path:          /languages
 * License:              GPLv2 or later
 * License URI:          http://www.gnu.org/licenses/gpl-2.0.html
 */

defined( 'ABSPATH' ) || die;

if ( ! defined( 'ATUM_VERSION' ) ) {
	define( 'ATUM_VERSION', '1.9.55' );
}

if ( ! defined( 'ATUM_WC_MINIMUM_VERSION' ) ) {
	define( 'ATUM_WC_MINIMUM_VERSION', '5.0' );
}

if ( ! defined( 'ATUM_WP_MINIMUM_VERSION' ) ) {
	define( 'ATUM_WP_MINIMUM_VERSION', '5.9' );
}

if ( ! defined( 'ATUM_PHP_MINIMUM_VERSION' ) ) {
	define( 'ATUM_PHP_MINIMUM_VERSION', '7.4' );
}

if ( ! defined( 'ATUM_PATH' ) ) {
	define( 'ATUM_PATH', plugin_dir_path( __FILE__ ) );
}

if ( ! defined( 'ATUM_URL' ) ) {
	define( 'ATUM_URL', plugin_dir_url( __FILE__ ) );
}

if ( ! defined( 'ATUM_BASENAME' ) ) {
	define( 'ATUM_BASENAME', plugin_basename( __FILE__ ) );
}

if ( ! defined( 'ATUM_TEXT_DOMAIN' ) ) {
	define( 'ATUM_TEXT_DOMAIN', 'atum-stock-manager-for-woocommerce' );
}

if ( ! defined( 'ATUM_SHORT_NAME' ) ) {
	define( 'ATUM_SHORT_NAME', 'atum' );
}

if ( ! defined( 'ATUM_PREFIX' ) ) {
	define( 'ATUM_PREFIX', 'atum_' );
}

if ( ! defined( 'ATUM_DEBUG' ) ) {
	define( 'ATUM_DEBUG', FALSE );
}

// Check minimum PHP version required.
if ( version_compare( phpversion(), ATUM_PHP_MINIMUM_VERSION, '<' ) ) {

	add_action( 'admin_notices', function() {
		?>
		<div class="error fade">
			<p>
				<strong>
					<?php
					/* translators: the minimum PHP version */
					echo esc_html( sprintf( __( 'ATUM requires PHP version %s or greater. Please, update or contact your hosting provider.', ATUM_TEXT_DOMAIN ), ATUM_PHP_MINIMUM_VERSION ) ); ?>
				</strong>
			</p>
		</div>
		<?php
	} );

}
else {

	// Use Composer's autoloader and PSR4 for naming convention.
	require ATUM_PATH . 'vendor/autoload.php';
	\Atum\Bootstrap::get_instance();

}





Code Snippets 
<?php
/**
 * Plugin Name:  Code Snippets
 * Plugin URI:   https://codesnippets.pro
 * Description:  An easy, clean and simple way to run code snippets on your site. No need to edit to your theme's functions.php file again!
 * Author:       Code Snippets Pro
 * Author URI:   https://codesnippets.pro
 * License:      GPL-2.0-or-later
 * License URI:  license.txt
 * Text Domain:  code-snippets
 * Version:      3.9.5
 * Requires PHP: 7.4
 * Requires at least: 5.0
 *
 * @version   3.9.5
 * @package   Code_Snippets
 * @author    Shea Bunge <shea@codesnippets.pro>
 * @copyright 2012-2024 Code Snippets Pro
 * @license   GPL-2.0-or-later https://spdx.org/licenses/GPL-2.0-or-later.html
 * @link      https://github.com/codesnippetspro/code-snippets
 *
 * phpcs:disable Modernize.FunctionCalls.Dirname.FileConstant
 */

// Exit if accessed directly.
if ( ! defined( 'ABSPATH' ) ) {
	return;
}

// Halt loading here if the plugin is already loaded, or we're running an incompatible version of PHP.
if ( ! defined( 'CODE_SNIPPETS_FILE' ) && version_compare( phpversion(), '7.4', '>=' ) ) {

	/**
	 * The current plugin version.
	 *
	 * Should be set to the same value as set above.
	 *
	 * @const string
	 */
	define( 'CODE_SNIPPETS_VERSION', '3.9.5' );

	/**
	 * The full path to the main file of this plugin.
	 *
	 * This can later be passed to functions such as plugin_dir_path(), plugins_url() and plugin_basename()
	 * to retrieve information about plugin paths.
	 *
	 * @since 2.0.0
	 * @const string
	 */
	define( 'CODE_SNIPPETS_FILE', __FILE__ );

	/**
	 * Used to determine which version of Code Snippets is running.
	 *
	 * @since 3.0.0
	 * @onst  boolean
	 */
	define( 'CODE_SNIPPETS_PRO', false );

	require_once dirname( __FILE__ ) . '/php/load.php';
} else {
	require_once dirname( __FILE__ ) . '/php/deactivation-notice.php';
}




WP phpMyAdmin

<?php
/*
 * Plugin Name:   WP phpMyAdmin
 * Description:   Read the <a href="https://wordpress.org/plugins/wp-phpmyadmin-extension/">official readme</a> of this plugin.
 * Text Domain:   wp-phpmyadmin-extension
 * Domain Path:   /languages
 * Version:       5.2.2.01
 * WordPress URI: https://wordpress.org/plugins/wp-phpmyadmin-extension/
 * Plugin URI:    https://puvox.software/software/wordpress-plugins/?plugin=wp-phpmyadmin-extension
 * Contributors:  puvoxsoftware,ttodua
 * Author:        Puvox.software
 * Author URI:    https://puvox.software/
 * Donate Link:   https://paypal.me/Puvox
 * License:       GPL-3.0
 * License URI:   https://www.gnu.org/licenses/gpl-3.0.html
*/

declare(strict_types=1);

namespace WpPhpMyAdminExtension
{
  if (!defined('ABSPATH')) exit;
  require_once( __DIR__."/library.php" );
  require_once( __DIR__."/library_wp.php" );
  
  class PluginClass extends \Puvox\wp_plugin
  {

    protected $required_version = "7.2.0";

    public function declare_settings()
    {
        $this->initial_static_options    =
        [
            'has_pro_version'        => 0, 
            'show_opts'              => true, 
            'show_rating_message'    => true, 
            'show_donation_footer'   => true, 
            'show_donation_popup'    => true, 
            'menu_pages'             => [
                'first' =>[
                    'title'           => 'WP-phpMyAdmin', 
                    'default_managed' => 'network',            // network | singlesite
                    'required_role'   => 'install_plugins',
                    'level'           => 'mainmenu', 
                    'icon'            => $this->helpers->baseURL.'assets/media/menu_icon.png', 
                    'page_title'      => 'WP phpMyAdmin Options page',
                    'tabs'            => [],
                ],
            ]
        ];
    
        $this->initial_user_options   = 
        [        
            'randomCookieName'       => "pma_".$this->helpers->random_string(16), 
            'randomCookieValue'      => "pma_".$this->helpers->random_string(16), 
            'RandomFolderSuffix'     => "_".$this->helpers->random_string(23), 
            'manual_pma_login_url'   => '',
            'require_ip'             => true,
            'hide_phma_errors'       => false,
            'strip_slashes'          => true,
            'use_https'              => false,
            'is_localhost'           => $this->helpers->is_localhost
        ];
        
        $this->is_new_php = $this->helpers->above_version($this->required_version);
    }

    //by default, this will is disabled per requirements. Users can enable only for themselves.
    private $allow_work = true;
    
    public function __construct_my()
    {
        add_action('admin_init', [$this, 'setup_definitions'], 2 );
        add_action('admin_init', [$this, 'if_needs_redirect_to_pma'], 3);
        add_action('wp_logout', [$this, 'logout_pma_clear'], 33 );
    }

    // =========================================================================== //
    // =========================================================================== //

    public function setup_definitions()
    {
        // Don't save in DB table ! this is for multi-instance installations
        try{
            $prefix = '<?php //';
            if ( file_exists($a=__DIR__.'/lib/name.php') ) {
                $suffix = str_replace($prefix, '', file_get_contents($a));
            }
            else {
                $suffix = $this->opts['RandomFolderSuffix'];
                $this->file_put_contents($a, $prefix . $suffix);
            }
        }
        catch(\Exception $ex){
            _e("DIRECTORY SEEMS NOT WRITABLE! WP-PHPMYADMIN PLUGIN WILL NOT WORK. Fix the permissions, or delete the plugin.");
            echo $ex->getMessage();
            $this->allow_work=false;
            return;
        }

        $this->lib_relpath            = '/lib';    
        $this->lib_absPath            = __DIR__ . $this->lib_relpath;      
        $this->pma_name               = "phpMyAdmin". $suffix;   
        $this->pma_name_real          = "phpMyAdmin"; 
        $this->pma_relpath            = $this->lib_relpath . '/'. $this->pma_name;
        $this->pma_relpath_real       = $this->lib_relpath . '/'. $this->pma_name_real;
        $this->pma_abspath            = __DIR__ . $this->pma_relpath;     
        $this->pma_abspath_real       = __DIR__ . $this->pma_relpath_real;
         
        $this->pma_mainpage_from_plugin= $this->pma_relpath.'/index.php' ;
        $this->pma_mainpage_url      = $this->helpers->baseURL    . substr($this->pma_mainpage_from_plugin,1);
        $this->pma_mainpage_path     = $this->pma_abspath    . '/index.php';
        
        $this->pma_zipPath           = $this->lib_absPath    . '/phpMyAdmin.zip'; 
        $this->pma_langfiles_zipPath = $this->lib_absPath    . '/phpMyAdmin_langs.zip'; 
        $this->pma_sessionfile       = $this->pma_abspath    . '/_session_temp.php'; 
        $this->pma_sessionAllowfile  = $this->pma_abspath    . '/_session_temp_allow.php';
        $this->pma_sessionDbfile     = $this->pma_abspath    . '/_session_temp_db_name_'. $this->helpers->array_value($_SERVER,'HTTP_HOST','undefined_server') .'.php';
        $this->path_to_pma_config    = $this->pma_abspath    . '/config.inc.php';
        $this->path_to_def_config    = __DIR__ . '/default_config.php';
        $this->path_to_pma_common    = $this->pma_abspath    . '/libraries/classes/Common.php';
        $this->path_to_def_common    = __DIR__ . '/default_common_inc_code.php';
        //deleted targets //details: https://goo.gl/tCWdEv
        $this->pma_delete_dirs       = [ '/js/src', '/vendor/tecnickcom/tcpdf', '/locale', '/themes/original', '/themes/bootstrap', '/themes/metro', '/doc', '/setup', '/examples', '/install', '/js/vendor/openlayers', '/vendor/phpmyadmin/sql-parser/locale', 'js/vendor/openlayers/OpenLayers.js.map'];      //
        $this->pma_delete_files      = ['/ChangeLog', '/composer.lock', '/yarn.lock'];    
        $this->pma_create_files      = ['/vendor/tecnickcom/tcpdf/tcpdf.php'];    
        $this->conflict_file_1       = $this->pma_abspath . '/vendor/phpmyadmin/motranslator/src/functions.php';
        $this->replace_export_pdf_file= $this->pma_abspath . '/libraries/classes/Pdf.php';
    }
     
    private function installed() {
        return !(is_dir($this->pma_abspath_real) && !is_dir($this->pma_abspath) );
    }
    private function initialize_unpacked_pma()
    {
        if (!$this->installed())  
        {
            // avoid simultaneous re-creations caused by WP load from other instances
            $this->lockFile=__DIR__."/install_lock.txt";
            $this->locker    = fopen( $this->lockFile, "w+"); 
            if (flock($this->locker,LOCK_EX))  
            { 
                if(!$this->installed()) //check again after LOCK 
                {
                    $this->helpers->try_increase_exec_time(120);

                    //rename files
                    $dir = $this->pma_abspath_real; // $this->getPMA_FolderName();
                    // private function getPMA_FolderName(){
                    //     $x = glob($this->lib_absPath.'/phpMyAdmin*',  GLOB_ONLYDIR);  return (!empty($x) ? $x[0] : "");
                    // }

                    if(!empty($dir) && !rename($dir, $this->pma_abspath )) {
                        exit(__('Failure: can\'t rename <code>'.$dir.'</code> to <code>'.$this->pma_abspath.'</code>. Either do it manually from FTP, or try completely re-install the plugin.', 'wp-phpmyadmin-extension') );
                        usleep(500000);
                    }

                    // delete extra directories
                    foreach($this->pma_delete_dirs as $eachDir){
                        $fullPath = $this->helpers->realpath($this->pma_abspath.'/'.$eachDir.'/');
                        if( is_dir($fullPath) ){
                            $this->helpers->file->delete_directory($fullPath);
                        }
                    }
                    // delete extra files
                    foreach($this->pma_delete_files as $eachFile){
                        $fullPath = $this->pma_abspath.'/'.$eachDir.'/';
                        if( file_exists($fullPath) ){
                            unlink($fullPath);
                        }
                    }

                    // strip-out PDF export functionality (because we have removed technikPdf package from vendor-libraroes to save space)
                    $this->file_put_contents($this->replace_export_pdf_file, '<?php declare(strict_types=1);  namespace PhpMyAdmin { class Pdf { public function __construct() { } } }');

                    // create extra directories & files
                    foreach($this->pma_create_files as $eachFile){
                        $file = $this->pma_abspath.'/'.$eachFile; $this->helpers->file->create_directory( dirname($file) );
                        $this->file_put_contents($file,""); 
                    }


                    // create config
                    if(is_admin())
                    {
                        $force =  false;
                        if( $this->helpers->is_localhost != $this->opts['is_localhost']){
                            $force =  true;
                            $this->opts['is_localhost']=$this->helpers->is_localhost;
                            $this->update_opts();
                        }
                        // MY NOTE: config.inc.php should alwyas be in pma folder 
                        // include_once( dirname( dirname(dirname( dirname(__DIR__) ) ) ).'/wp_phpmyadmin_config.inc.php' );
                        if(!file_exists($this->path_to_pma_config) || $force)
                        {
                            $content = file_get_contents($this->path_to_def_config);
                            $content = str_replace('___ALLOWNOPASS___',            ($this->helpers->is_localhost ? "true" : "false"),                $content);
                            $content = str_replace('___BLOWFISHSECRET___',        '\''. addslashes($this->create_blowfish_secret()).'\'',    $content);
                            $content = str_replace('___LANG___',                '\''.$this->static_settings['lang'].'\'',                $content);
                            $content = str_replace('___DBARRAY___',                '[file_get_contents(__DIR__."/_session_temp_db_name_".$_SERVER["HTTP_HOST"].".php")]',    $content);   //DB_NAME //$_COOKIE["pma_DB_NAME"]

                            $uri_to_index = $this->helpers->slash_normalize_url($this->helpers->remove_domain($this->helpers->baseURL . $this->pma_relpath));
                            $content = str_replace('___PmaAbsoluteUri___',    "'$uri_to_index'",    $content);
                            $content = str_replace('___SignOnUri___',    "'".$this->pmaLoginUrl()."'",    "$content");
                            $content = str_replace('___LogoutURL___',    "'".$this->pmaLogoutUrl()."'",    "$content");
                            //$content = str_replace( '___RELATIVEPATHTOFOLDER___',    '\'/plugins/wp-phpmyadmin/'.$this->pma_dirname.'\'',    $content);  
                            //
                            //$content = str_replace('___RESTRICTORCOOKIENAME___','\''.$this->opts['randomCookieName'].'\'',        $content);  
                            //$content = str_replace('___RESTRICTORCOOKIEVALUE___','\''.$this->opts['randomCookieValue'].'\'',    $content);  
                            
                            //solution for socket connections too , like : 'localhost:/run/mysqld/mysqld10.sock'
                            $dbhost    = DB_HOST;
                            $dbport    = '';
                            $connectionType    ='tcp';
                            $socket            ='';
                            // if custom format, i.e. .sock/mysql or 123.123.123.123:xxx
                            if( stripos($dbhost, ':')!==false )
                            {
                                if ( stripos($dbhost, '.sock')!==false ||  stripos($dbhost, '/mysql')!==false )
                                {
                                    preg_match('/(.*?):(.*)/', $dbhost, $n);
                                    if (!empty($n[2]))
                                    {
                                        $dbhost = $n[1];
                                        $connectionType = 'socket';
                                        $socket    = $n[2];
                                    }
                                }
                                else
                                {
                                    preg_match('/(.*?):(.*)/', $dbhost, $n);
                                    if (!empty($n[2]))
                                    {
                                        $dbhost = $n[1];
                                        $dbport    = $n[2];
                                    }
                                }
                            }
                            $content = str_replace('___HOSTADR___',             "'$dbhost'",                             $content);
                            $content = str_replace('___PORTADR___',             "'$dbport'",                             $content);
                            $content = str_replace('___CONNECTIONTYPE___',         "'$connectionType'",                     $content);
                            $content = str_replace('___SOCKET___',                 "'$socket'",                             $content);
                            $this->file_put_contents($this->path_to_pma_config, $content);
                        }
                    }
                    
                    //add content into common.inc
                    $cont = file_get_contents($this->path_to_pma_common);
                    $flag = "//_WPMA__REPLACED_\r\n";
                    if ( stripos($cont,$flag) === false )
                    {
                        $addition= $flag . 'require_once(__DIR__."/../../../../'.basename($this->path_to_def_common).'"); WP_PHPMYADMIN_CONFIG_ADDITION(__DIR__);';
                        if (stripos($cont,$phrase='ServerRequestFactory::createFromGlobals();')!==false) {
                            $common_inc_content_new  = $this->helpers->str_replace_first( $phrase, $phrase."\r\n".$addition, $cont );
                        }
                        else
                        {
							wp_die(__("internal issue of WP-phpMyAdmin plugin, as seems PMA changed their internal approach. Please report us by opening a ticket at https://wordpress.org/support/plugin/wp-phpmyadmin-extension/"));
                        }
                        $this->file_put_contents( $this->path_to_pma_common, $common_inc_content_new);
                    }

                    // rename conflicting function named __(    //old method: pastebin_com/raw/v652Ef1A
                    //$file = $this->pma_abspath .'/vendor/phpmyadmin/motranslator/src/functions.php';
                    //file_put_contents( $file,   str_replace('function __(', 'if (!function_exists("__")) { function __($str) { return __RENAMED(function __RENAMED(', file_get_contents($file) ) );
                    
                    //$this->disable_dir_browsing_in_htaccess( $this->lib_absPath );
                }
                flock($this->locker,LOCK_UN);
            } //end locker
            fclose($this->locker);
            if (file_exists($this->lockFile)) @unlink($this->lockFile);
        }
    }
    

    
    //from PMA
    // same as:  public function generateRandom($length)

    private function create_blowfish_secret(){
        $blowfishSecret = '';
        $random_func = (function_exists('openssl_random_pseudo_bytes')) ? 'openssl_random_pseudo_bytes' : 'phpseclib\\Crypt\\Random::string';
        while (strlen($blowfishSecret) < 32) {
            $byte = $random_func(1);
            // We want only ASCII chars
            if (ord($byte) > 32 && ord($byte) < 127) {
                $blowfishSecret .= $byte;
            }
        }
        return $blowfishSecret;
    }


    // ======

    public function create_session_file($force=false){ 
        $new_content = '<?php $sess_vars = ["time"=>'.time().', "name"=>"wp_pma_'.$this->helpers->random_string(14).'",  "value"=>"wp_pma_'.$this->helpers->random_string(23).'",  "require_ip"=>'.($this->opts['require_ip']? 'true':'false').', "ip"=>"'.$this->helpers->ip.'", "strip_slashes"=>'. ($this->opts['strip_slashes']? 'true':'false') .'];'; 

        $create=false;
        if($force || !file_exists($this->pma_sessionfile)){
            $create= true;
        }
        else{
            include($this->pma_sessionfile);
            //don't reset if login happens in last 30 seconds again.
            if( $sess_vars["time"] + 30 < time() ){
                $create = true;
            }
        } 
        if ($create) $this->file_put_contents($this->pma_sessionfile, $new_content);
    } 


    public function session_pre_pma(){
        // Use cookies for session 
        ini_set('session.use_cookies', 'true');
        // Change this to true if using phpMyAdmin over https
        $secure_cookie = $this->helpers->is_https;
        // Need to have cookie visible from parent directory
        session_set_cookie_params(0, '/', '', $secure_cookie, true);
        // Create signon session
        $session_name = 'SignonSession';
        session_name($session_name);
        // Uncomment and change the following line to match your $cfg['SessionSavePath']
        session_save_path(sys_get_temp_dir());
        session_start();
    }

    public function create_signon($login){ 
        try{
            // https://docs.phpmyadmin.net/en/latest/setup.html#signon-authentication-mode '
            $this->session_pre_pma();
            if ($login)
            {
                // Store there credentials 
                $_SESSION['PMA_single_signon_user'] = DB_USER;
                $_SESSION['PMA_single_signon_password'] = DB_PASSWORD;
                // the below are predefined in config.inc
                //$_SESSION['PMA_single_signon_host'] = '127.0.0.1';
                //$_SESSION['PMA_single_signon_port'] = 3306;
                // Update another field of server configuration 
                $_SESSION['PMA_single_signon_cfgupdate'] = ['verbose' => 'Signon test'];
                $_SESSION['PMA_single_signon_HMAC_secret'] = hash('sha1', uniqid(strval(rand()), true));

                $id = session_id();
                //header('Location: ../index.php');
            } else {
                unset($_SESSION['PMA_single_signon_user']);
                unset($_SESSION['PMA_single_signon_password']);
                unset($_SESSION['PMA_single_signon_cfgupdate']);
                unset($_SESSION['PMA_single_signon_HMAC_secret']);
            }
            // Close that session 
            if (!session_write_close() ){
                exit(__("Can not create the session file using 'session_write_close'. Only after fixing that, you will be able to enter PMA"));
            }
        }
        catch (\Exception $e){
            exit(__("Error: could not create the session file. " .$e->getMessage()));
        }
    }

    public function create_userip_file(){ 
        $this->file_put_contents($this->pma_sessionAllowfile, $this->helpers->ip);
        $this->file_put_contents($this->pma_sessionDbfile, DB_NAME);
        include($this->pma_sessionfile);
        if(empty($_COOKIE[$sess_vars["name"]]) || $_COOKIE[$sess_vars["name"]] != $sess_vars["value"] ){
            $hours = 3*60*60;
            $this->helpers->set_cookie($sess_vars["name"], $sess_vars["value"], $hours);
            $this->helpers->set_cookie("pma_DB_NAME", DB_NAME, $hours);
        }
    }

    public function replace_in_file($file, $from_pattern, $to){
        if(file_exists($file))
        {
            $cont= file_get_contents($file);
            $new_cont= preg_replace($from_pattern, $to, $cont);
            $this->file_put_contents($file, $new_cont);
        }
    }

    public function checkShowLastLoginError(){
        // just my addition, to 
        $this->session_pre_pma();
        if (isset($_SESSION['PMA_single_signon_error_message'])) {
            _e("Go back to plugin's dashboard page. Last PMA login error was:" . $_SESSION['PMA_single_signon_error_message']);
            exit;
        }
        session_write_close();
    }

    public function logout_pma_clear($user_id){
        // clear PMA signon
        $this->create_signon(false); 
    }


    public function pmaLoginUrl(){
        return trailingslashit(admin_url()).'?rand='.rand(1,99999999).'&goto_wp_phpmyadmin=1';
    }
    public function pmaLogoutUrl(){
        return trailingslashit(admin_url()).'?rand='.rand(1,99999999).'&pma_logout=1';
    }

    // https://docs.phpmyadmin.net/en/latest/setup.html#signon-authentication-mode 
    public function if_needs_redirect_to_pma()
    { 
        // for manual logout
        if(isset($_GET['pma_logout']))
        {
            $this->create_signon(false); 
            wp_die("Logout done!");
        }

        if( isset($_GET['goto_wp_phpmyadmin']) ){ 
            if( current_user_can('install_plugins') && current_user_can("manage_options") )
            { 
                $this->checkShowLastLoginError();

                if (empty($this->opts['ssl_error_shown'])) {
                    $this->opts['ssl_error_shown']=1; $this->update_opts();
                }
                
                if(isset($_GET['hosting_pma'])){
                    $m_url    = sanitize_url($this->opts['manual_pma_login_url']);
                    if( stripos( $m_url , '/index.php') === false){
                        $m_url .=  ! $this->helpers->ends_with($m_url, '/')  ?   '/index.php' : 'index.php';
                    }
                    $this->chosen_server_url = $m_url;
                }
                else{
                    $this->chosen_server_url = $this->pma_mainpage_url;
                    //$this->helpers->disable_cache(true);
                    // when chosen our installed pma-url, then we can use protection too
                    // p.s. SESSIONS DOESNT WORK for some reasons, probably WP resets then in 'shutdown' and start... SO WE USE COOKIES... 
                    $this->create_session_file();
                    $this->create_userip_file(); 
                    $this->create_signon(true);
                     //debug ::    $this->helpers->set_cookie('xxxxxxx', json_encode($_SESSION) );
                }
				$this->helpers->php_redirect($this->chosen_server_url);
				// old methods don't work : https://pastebin_com/ERNBRY56 &&  https://pastebin_com/5ydiUKsj
                exit;
            }
            else{
                wp_die(__("You do not have enough privilegges to open this page."));
            }
        }
        return;
    }



    public function opts_page_output()
    {  
        $this->settings_page_part("start", "first");
        ?> 
        <style>
        p.submit { text-align:center; }
        .settingsTitle{display:none;}
        .myplugin {padding:10px;}
        .myplugin #old_pma_install:disabled{opacity:0.3;}
        .myplugin .enterb{font-size:1.5em; padding:10px; } 
        #mainsubmit-button{display:none; background:green;}
        .myplugin .sample_disabled{opacity:0.3;}
        body .ui-tooltip{background:pink;}
        td:nth-child(3) { width: 280px; }
        .myplugin .comingsoon{ opacity:0.4; }
        .warning_ssl_img{ text-align:center; }
        .warning_ssl_img img{ filter: sepia(0.6) contrast(1.1); }
        .installed_logins .manual_login {display:none;}
        .red_warning {color:orange;}
        .error_ {color:red;}
        </style>

        <?php
        $this->setup_definitions();
        if ($this->allow_work) $this->initialize_unpacked_pma();
        else _e("WP-PHPMYADMIN can not work on your server. Try to reinstall plugin and note any issues it might show.");
        ?>

        <?php if ($this->active_tab=="Options") 
        { 
            //if form updated
            if( $this->checkSubmission() ) 
            { 
                $this->opts['manual_pma_login_url']    = sanitize_url($_POST[ $this->plugin_slug ]['manual_pma_login_url']);
                
                $this->opts['use_https']        = isset($_POST[ $this->plugin_slug ]['use_https']); 
                $this->opts['strip_slashes']    = isset($_POST[ $this->plugin_slug ]['strip_slashes']); 
                $this->opts['require_ip']        = isset($_POST[ $this->plugin_slug ]['require_ip']); 
                $this->opts['hide_phma_errors']    = isset($_POST[ $this->plugin_slug ]['hide_phma_errors']); 
                $this->update_opts(); 
                
                if (isset($_POST[ $this->plugin_slug ]['install_languages'])) {
                    $this->obtainLanguagePackages();
                }
                //reflect changes immediately
                $this->replace_in_file($this->path_to_pma_config, '/\$cfg\[\WSendErrorReports\W\]\s+=\s+\W(.*?)\W/', '$cfg["SendErrorReports"] = \''. ($this->opts['hide_phma_errors'] ? 'never':'ask') .'\''); 
            }


            $this->ssl_notice_msg = __("This is a one-time message! <br/><br/> Seems that your site doesn\\'t use HTTPS. We strongly recommend to use HTTPS (SSL) with PhpMyAdmin (Automatic login at this moment works only for HTTPS). To use this feature, then you should bypass the SSL warning on the next page, like shown on this screenshot: ", "wp-phpmyadmin-extension") ."<br/><div class=\\'warning_ssl_img\\'><img src=\\'".$this->helpers->baseURL."/assets/media/example_warning.png\\' /></div>".__("If the next page doesn\\'t work at all, then uncheck the HTTPS checkbox on this page, or try to open your WP-Dashboard with <code>https://</code> prefix and then try to enter PhpMyAdmin", "wp-phpmyadmin-extension");

            $url_to_open = $this->pmaLoginUrl();
            ?> 
        
            <form class="mainForm" method="post" action="">
            
            <table class="form-table">
                <tr class="installed_logins">
                    <td><h3><?php _e("phpMyAdmin in your WP", 'wp-phpmyadmin-extension');?></h3></td>
                    <td>
                    <?php  
                        $sitewides = get_site_option('active_sitewide_plugins');
                        $singlesites= get_site_option('active_plugins');
                        $ITHEMES_SLUG = 'better-wp-security/better-wp-security.php';
                        if (is_plugin_active('better-wp-security') || ( is_array($sitewides) && array_key_exists($ITHEMES_SLUG, $sitewides) ) || ( is_array($singlesites) && in_array($ITHEMES_SLUG, $singlesites) ) ) {
                            $path = '/admin.php?page=itsec&path=%2Fsettings%2Fconfigure%2Fadvanced%2Fsystem-tweaks';
                            _e('<br/> <b style="color:red;">(Note: Seems you are using iThemes Security, which places specific restriction in htaccess. So,you might need to turn off "Disable PHP in Plugins" setting :  <a target="_blank" href="'. (is_multisite() ? network_admin_url($path) : admin_url($path)).'"> Security > Settings > System Tweaks > PHP in Plugins </a>, othewise you might be restricted to enter PMA)</b>');
                        }
                    ?>
                    <?php  
                    $error=false;
                    foreach ( array_filter($this->is_new_php ? ['hash','ctype'] : [] ) as $extension)
                    {
                        if(!extension_loaded($extension)) { 
                            $error=true;
                            _e('<div class="error_">extension <code>'.$extension.'</code> not enabled on your server. PhpMyAdmin can not work, unless you(or your hoster) enables it</div>', 'wp-phpmyadmin-extension');
                        }
                    }
                    
                    if (!$this->is_new_php)
                    {
                        _e('<div class="error_">Your server\'s PHP version is lower than required '.$this->required_version.'. The latest PhpMyAdmin can\'t work, so we <b>strongly</b> recommend to contact your hosting administrator to update your obsolete PHP version.</div>', 'wp-phpmyadmin-extension');
                        if (!file_exists($this->pma_zipPath)) {
                            $error=true;
                            //_e('<div class="error_2">If neither your hosting provider can help you, then as a temporary solution, you can <button id="old_pma_install">download & install PhpMyAdmin 4.9.4</button> from official website, but we strongly recommend to upgrate your PHP and then you will be able to use latest up-to-date version, instead of using old version.</div>', 'wp-phpmyadmin-extension');
                        }
                    }

                    if ( ! is_writable(dirname(__DIR__)) ) 
                        _e('<div class="error_">Your <code>WP-CONTENT/PLUGINS/WP-PHPMYADMIN-EXTENSION</code> directory is not writable. Correct that at first, from hosting/sFTP settings</div>');

                    ?>
                    </td>
                    <td>
                    <p class="submit automatic_login">
                        <?php
                        if (isset($this->PMA_LAST_LOGIN_ERROR)) {
                            echo 
                            '<p class="error">'
                            . __('Last error: ') .$this->PMA_LAST_LOGIN_ERROR
                            .'</p>';
                        }
                        ?>
                        <a class="<?php if (!is_dir($this->pma_abspath) || $error) echo "sample_disabled";?> button button-primary type_auto enterb enter_automatic" target="_blank" href="<?php echo $url_to_open;?>&automatic_login" id="installed_automatic" onclick="show_ssl_wanring1(event, this);"><?php _e("Enter local phpMyAdmin", 'wp-phpmyadmin-extension');?></a> 
                        <!-- <br/><span style="color:red;">(Note: Don't forget to logout from PMA after you finish your work there)</span> -->
                    </p> 
                    </td>
                </tr> 

                <tr class="hostinged_logins">
                    <?php $pma_url = $this->helpers->domain.'/phpmyadmin/'; ?>
                    <td><h3><?php _e("phpMyAdmin on hosting:", 'wp-phpmyadmin-extension');?></h3></td>
                    <td>
                    <?php _e('If above method doesn\'t work for you, you can use an alternative - some hostings might already have phpMyAdmin setup for customers. If so, just paste the phpMyAdmin login page url here:', 'wp-phpmyadmin-extension');?>
                    <input type="text" class="regular-text" id="manual_pma_login_url" data-onchange-save="true"  data-onchange-hide=".type_manual" name="<?php echo $this->plugin_slug;?>[manual_pma_login_url]" value="<?php echo esc_url($this->opts['manual_pma_login_url']);?>" placeholder="" />  
                    <br/><?php _e('( That url might be <code><a href="'.$pma_url.'" target="_blank">'.$pma_url.'</a></code> or <code>https://xyz123.yourhosting.com/phpmyadmin/</code>. You can find out that url in your hosting\'s Control-Panel &gt; <b>phpMyAdmin</b> and you will be redirected to "login" url. Then paste that base url here.)', 'wp-phpmyadmin-extension');?>
                    </td>
                    <td>
                    <p class="submit"><a class="button button-primary type_manual enterb enter_manual" target="_blank"  href="<?php if(empty($this->opts['manual_pma_login_url'])) echo "javascript:alert('url is empty');void(0);"; else if(stripos($this->opts['manual_pma_login_url'], '//')===false) echo "javascript:alert('incorrect url format');void(0);"; else echo $url_to_open.'&hosting_pma&manual_login';?>"><?php _e("Enter hosting's phpMyAdmin", 'wp-phpmyadmin-extension');?></a></p>
                    <!-- <p class="submit"><a class="button button-primary type_manual enterb enter_automatic comingsoon" target="_blank"  href="<?php if(empty($this->opts['manual_pma_login_url'])) echo "javascript:alert('url is empty');void(0);"; else if(stripos($this->opts['manual_pma_login_url'], '//')===false) echo "javascript:alert('incorrect url format');void(0);"; else echo $url_to_open.'&hosting_pma&automatic_url';?>" id="hosting_automatic" ><?php _e("Login Automatically", 'wp-phpmyadmin-extension');?></a></p> -->
                    </td>
                </tr>
                
                <tr>
                    <td></td>
                    <td></td>
                    <td>
                        <b><p class="description"><?php _e("Credentials:", 'wp-phpmyadmin-extension');?></p></b> <?php _e('DB Username', 'wp-phpmyadmin-extension');?>: <input type="text" value="<?php echo DB_USER;?>" disabled />
                        <br/><?php _e('DB Password', 'wp-phpmyadmin-extension');?>: <b><?php _e('Get from wp-config.php', 'wp-phpmyadmin-extension');?></b>
                        <br/>
                    </td>
                </tr>
                <?php if ( !is_ssl() ) { ?>
                <tr>
                    <td class="red_warning"><?php _e("Use HTTPS (in case it does not automatically use)", 'wp-phpmyadmin-extension');?> <?php echo $this->helpers->question_mark($this->ssl_notice_msg, $dialogType=2);?></td> 
                    <td><input type="checkbox" name="<?php echo $this->plugin_slug;?>[use_https]" <?php checked($this->opts['use_https']);?> data-onchange-save="true" /></td>
                    <td></td>
                </tr>
                <?php } ?>
                <tr>
                    <td><?php $ip=$this->helpers->ip; _e("Restrict access only to current IP (<code>$ip</code>) to login into PMA <br/>(in rare cases, if you have continiously changing dynamic IP address, then you will need to uncheck IP restriction)", 'wp-phpmyadmin-extension');?></td> 
                    <td><input type="checkbox" name="<?php echo $this->plugin_slug;?>[require_ip]" <?php checked($this->opts['require_ip']);?> data-onchange-save="true" /> </td>
                    <td></td>
                </tr>
                <tr>
                    <td><?php _e('Hide errors in PMA <br/>(if you face error popup-boxes in phpMyAdmin frequently, you can hide them)', 'wp-phpmyadmin-extension');?></td> 
                    <td><input type="checkbox" name="<?php echo $this->plugin_slug;?>[hide_phma_errors]" <?php checked($this->opts['hide_phma_errors']);?> data-onchange-save="true" /> </td>
                    <td></td>
                </tr>
                <tr>
                    <td><?php _e('Strip slashes in PMA <br/>(if you see that when you update a textfield in phpMyAdmin, and extra backslash <code>\\</code> is added in front of <code>\\</code> or <code>\'</code> or <code>"</code> characters, then check this) :', 'wp-phpmyadmin-extension');?></td> 
                    <td><input type="checkbox" name="<?php echo $this->plugin_slug;?>[strip_slashes]" <?php checked($this->opts['strip_slashes']);?> data-onchange-save="true" /> </td>
                    <td></td>
                </tr>
                <?php if ($this->checkNeedLanguageFiles()) { ?>
                <tr>
                    <td><svg width="24" height="24" xmlns="http://www.w3.org/2000/svg" fill-rule="evenodd" clip-rule="evenodd"><path d="M12.02 0c6.614.011 11.98 5.383 11.98 12 0 6.623-5.376 12-12 12-6.623 0-12-5.377-12-12 0-6.617 5.367-11.989 11.981-12h.039zm3.694 16h-7.427c.639 4.266 2.242 7 3.713 7 1.472 0 3.075-2.734 3.714-7m6.535 0h-5.523c-.426 2.985-1.321 5.402-2.485 6.771 3.669-.76 6.671-3.35 8.008-6.771m-14.974 0h-5.524c1.338 3.421 4.34 6.011 8.009 6.771-1.164-1.369-2.059-3.786-2.485-6.771m-.123-7h-5.736c-.331 1.166-.741 3.389 0 6h5.736c-.188-1.814-.215-3.925 0-6m8.691 0h-7.685c-.195 1.8-.225 3.927 0 6h7.685c.196-1.811.224-3.93 0-6m6.742 0h-5.736c.062.592.308 3.019 0 6h5.736c.741-2.612.331-4.835 0-6m-12.825-7.771c-3.669.76-6.671 3.35-8.009 6.771h5.524c.426-2.985 1.321-5.403 2.485-6.771m5.954 6.771c-.639-4.266-2.242-7-3.714-7-1.471 0-3.074 2.734-3.713 7h7.427zm-1.473-6.771c1.164 1.368 2.059 3.786 2.485 6.771h5.523c-1.337-3.421-4.339-6.011-8.008-6.771"/></svg> <?php _e('Install all languages for PhpMyAdmin:', 'wp-phpmyadmin-extension');?></td> 
                    <td><input type="checkbox" name="<?php echo $this->plugin_slug;?>[install_languages]" data-onchange-save="true" /> </td>
                    <td></td>
                </tr>
                <?php } ?>
            </table>
            
            <?php $this->nonceSubmit();  ?>
            </form>
 
            
            <script> 
            // warning tooltips
            shown_error_once = 0;
            function show_ssl_wanring1(e, elem){
                lastEl = jQuery(elem); //jQuery(this) 
                if(location.protocol != 'https:')
                {
                    if (shown_error_once || <?php echo ( array_key_exists('ssl_error_shown', $this->opts) ? "true" : "false"); ?>) return;
                    shown_error_once = 1;
                    jQuery('<div><?php echo $this->ssl_notice_msg;?></div>').dialog({
                        modal:true,
                        width:700,
                        close: function(){ document.getElementById(lastEl.attr("id")).click(); }
                    });
                    e.preventDefault();
                }
            }



            jQuery(function(){ 
                jQuery(".comingsoon").attr("title", "Coming soon").on("click", function(e){e.preventDefault();}); 
                
                jQuery(".myplugin").tooltip({ show: { effect: "blind", duration: 800 } }); 
                
                jQuery("#old_pma_install").on("click", function(e){
                    var targetEl= this;
                    e.preventDefault();
                    PuvoxLibrary.backend_call
                    (
                        {
                            'act': 'old_pma_install' 
                        },
                        function(response)
                        {
                            PuvoxLibrary.message(response);
                        }
                    );
                    window.setTimeout( function(){ PuvoxLibrary.message("<?php _e('Please don\'t refresh the page untill it refreshes automatically (might need up to 30-60 seconds).', 'wp-phpmyadmin-extension');?>"); }, 2000);
                    //window.setTimeout( function(){ jQuery('.ttDialog').dialog('close'); }, 7000);
                });

            });
            </script>

        <?php 
        } 

        $this->settings_page_part("end", "");
    } 

    private function checkNeedLanguageFiles () {
        return (!is_dir($this->pma_abspath.'/locale'));
    }
    private function obtainLanguagePackages () {
        $lang_files_zip = 'https://plugins.svn.wordpress.org/wp-phpmyadmin-extension/assets/pma-locales.zip';
        wp_remote_get( $url=$lang_files_zip, ['timeout'=>300,  'stream'=>true,  'filename'=>$this->pma_langfiles_zipPath ] );
        $this->helpers->unzip($this->pma_langfiles_zipPath, $this->pma_abspath);
        usleep(500000);
        unlink($this->pma_langfiles_zipPath);
    }

    public function backend_call($act)
    {
        // removed : https://pastebin_com/Pi6jCbrf
    }


    public function file_put_contents($path, $content, $third = null)
    {
        $dir = dirname($path);
        if(!is_dir($dir))  $this->helpers->file->create_directory($dir);
        $path = $this->helpers->realpath($path);  
        $content = is_array($content) || is_object($content) ? json_encode($content) : $content;
        if ( is_writable( $dir ) ){
            return file_put_contents($path, $content, ($third==null ? LOCK_EX : $third | LOCK_EX) );
        }
        else{
            throw new \Exception("This plugin doesn't have a permission to write file at:". $path);
        }
    }
    
    
    
    
  } // End Of Class





  $GLOBALS[__NAMESPACE__] = new PluginClass();

} // End Of NameSpace
?>



ShopEngine 


<?php

/**
 * Plugin Name: ShopEngine
 * Plugin URI:  https://wpmet.com/plugin/shopengine
 * Description: ShopEngine is the most-complete WooCommerce template builder for Elementor. It helps you build and customize the single product page, cart page, archive page, checkout page, order page, my account page, and thank-you page from scratch. It also packed with product comparison, wishlist, quick view, and variation swatches etc.
 * Version: 4.8.9
 * Author: Wpmet
 * Author URI:  https://wpmet.com
 * Text Domain: shopengine
 * Domain Path: /languages
 * License:  GPLv3
 * License URI: https://www.gnu.org/licenses/gpl-3.0.txt
 */


defined('ABSPATH') || exit;


require_once __DIR__ . '/autoloader.php';
require_once __DIR__ . '/utils/global-helper.php';

require_once plugin_dir_path( __FILE__ ) . 'utils/notice.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/notice/notice.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/banner/banner.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/plugins/plugins.php';

require_once plugin_dir_path( __FILE__ ) . 'utils/stories/stories.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/pro-awareness/pro-awareness.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/emailkit/emailkit.php';
require_once plugin_dir_path( __FILE__ ) . 'utils/metform-promo-banner/metform-promo-banner.php';


final class ShopEngine {

	const SHOPENGINE_PREFIX = 'shopengine-builder';

	/**
	 * Plugin Version
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function version() {
		return '4.8.9';
	}


	/**
	 * Package type
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function package_type() {
		return apply_filters('shopengine/core/package_type', 'free');
	}

	public static function landing_page($part = 'pricing') {
		$site = trailingslashit('https://wpmet.com/plugin/shopengine/' . $part);

		return $site;
	}


	static function license_status() {

		if(!class_exists('ShopEngine_Pro')) {
			return 'invalid';
		}

		if(ShopEngine\Libs\License\Helper::instance()->status() != 'valid') {
			return 'invalid';
		}

		return 'valid';
	}

	public static function license_data() {
		if(!class_exists('\ElementsKit_Lite\Libs\Framework\Classes\Utils')) {
			return [
				'key'            => '',
				'checksum'       => '',
				'plugin_package' => self::package_type(),
			];
		}

		return array_merge(
			ShopEngine\Libs\License\Helper::instance()->get_license(),
			['plugin_package' => self::package_type()]
		);
	}


	/**
	 * Product ID
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	static function product_id() {
		return '0';
	}


	/**
	 * Plugin Author Name
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	static function author_name() {
		return 'Wpmet';
	}

	public static function store_name() {
		return 'wpmet';
	}


	/**
	 * Minimum Elementor Version required to run the plugin.
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function min_el_version() {
		return '3.0.0';
	}


	/**
	 * Minimum PHP Version required to run the plugin
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function min_php_version() {
		return '7.0';
	}


	/**
	 * Minimum Woocommerce version required to run the plugin.
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function min_woo_version() {
		return '4.1';
	}


	/**
	 * Plugin file plugins's root file.
	 *
	 * @return string
	 * @since 1.0.0
	 *
	 */
	public static function plugin_file() {
		return __FILE__;
	}


	/**
	 * Plugin url
	 *
	 * @return mixed
	 * @since 1.0.0
	 */
	public static function plugin_url() {
		return trailingslashit(plugin_dir_url(__FILE__));
	}


	/**
	 * Plugin dir
	 *
	 * @return mixed
	 * @since 1.0.0
	 */
	public static function plugin_dir() {
		return trailingslashit(plugin_dir_path(__FILE__));
	}


	/**
	 * Plugin's widget directory.
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function widget_dir() {
		return self::plugin_dir() . 'widgets/';
	}


	/**
	 * Plugin's widget url.
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function widget_url() {
		return self::plugin_url() . 'widgets/';
	}

	/**
	 * Plugin's widget directory.
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function module_dir() {
		return self::plugin_dir() . 'modules/';
	}


	/**
	 * Plugin's widget url.
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function module_url() {
		return self::plugin_url() . 'modules/';
	}


	/**
	 * Plugin core directory
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function core_dir() {
		return self::plugin_dir() . 'core/';
	}

	/**
	 * Plugin core url
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function core_url() {
		return self::plugin_url() . 'core/';
	}


	/**
	 *
	 * @return string
	 * @since 1.0.0
	 */
	public static function views_dir() {
		return self::plugin_dir() . 'views/';
	}


	/**
	 * Constructor
	 *
	 * @since 1.0.0
	 * @access public
	 */
	public function __construct() {

		add_action('plugins_loaded', [$this, 'init'], 115);
	}



	public function init() {
		do_action('shopengine/before_loaded');
		
		// Declaring compatibility with custom order tables for the WooCommerce plugin.
		add_action( 'before_woocommerce_init', [ $this, 'woocommerce_custom_order_table_compatibility' ] );

		ShopEngine\Plugin::instance()->init();
		do_action('shopengine/after_loaded');
	}

	/**
	 * Compatibility with custom order tables for the WooCommerce plugin
	 * 
	 * @since 4.2.1
	 * @access public
	 * @return void
	 */
	public function woocommerce_custom_order_table_compatibility(){
		if ( class_exists( \Automattic\WooCommerce\Utilities\FeaturesUtil::class ) ) {
			\Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility( 'custom_order_tables', __FILE__, true );
		}
	}
}


new ShopEngine();

function activate_shopengine() {

	\ShopEngine\Core\Template_Cpt::instance()->init();

	flush_rewrite_rules();
}


function deactivate_shopengine() {}

register_activation_hook(__FILE__, 'activate_shopengine');

register_deactivation_hook(__FILE__, 'deactivate_shopengine');




WooCommerce
<?php
/**
 * Plugin Name: WooCommerce
 * Plugin URI: https://woocommerce.com/
 * Description: An ecommerce toolkit that helps you sell anything. Beautifully.
 * Version: 10.6.2
 * Author: Automattic
 * Author URI: https://woocommerce.com
 * Text Domain: woocommerce
 * Domain Path: /i18n/languages/
 * Requires at least: 6.8
 * Requires PHP: 7.4
 *
 * @package WooCommerce
 */

defined( 'ABSPATH' ) || exit;

if ( ! defined( 'WC_PLUGIN_FILE' ) ) {
	define( 'WC_PLUGIN_FILE', __FILE__ );
}

// Load core packages and the autoloader.
require __DIR__ . '/src/Autoloader.php';
require __DIR__ . '/src/Packages.php';

if ( ! \Automattic\WooCommerce\Autoloader::init() ) {
	return;
}
\Automattic\WooCommerce\Packages::init();

// Include the main WooCommerce class.
if ( ! class_exists( 'WooCommerce', false ) ) {
	include_once dirname( WC_PLUGIN_FILE ) . '/includes/class-woocommerce.php';
}

// Initialize dependency injection.
$GLOBALS['wc_container'] = new Automattic\WooCommerce\Container();

/**
 * Returns the main instance of WC.
 *
 * @since  2.1
 * @return WooCommerce
 */
function WC() { // phpcs:ignore WordPress.NamingConventions.ValidFunctionName.FunctionNameInvalid
	return WooCommerce::instance();
}

/**
 * Returns the WooCommerce object container.
 * Code in the `includes` directory should use the container to get instances of classes in the `src` directory.
 *
 * @since  4.4.0
 * @return \Automattic\WooCommerce\Container The WooCommerce object container.
 */
function wc_get_container() {
	return $GLOBALS['wc_container'];
}

// Global for backwards compatibility.
$GLOBALS['woocommerce'] = WC();

// Jetpack's Rest_Authentication needs to be initialized even before plugins_loaded.
if ( class_exists( \Automattic\Jetpack\Connection\Rest_Authentication::class ) ) {
	\Automattic\Jetpack\Connection\Rest_Authentication::init();
}



Wp Ultimate Review


<?php

/**
 * Plugin Name: Wp Ultimate Review
 * Description: The most advanced WordPress Review Plugin
 * Plugin URI: https://wpmet.com/
 * Author: Wpmet
 * Version: 2.3.9
 * Author URI: https://wpmet.com/
 * Text Domain: wp-ultimate-review
 * License: GPLv3
 * License URI: https://www.gnu.org/licenses/gpl-3.0.txt
 */

defined('ABSPATH') || exit;

/**
 * Defining static values as global constants
 * @since 1.0.0
 */
define('WUR_REVIEW_VERSION', '2.3.9');

define('WUR_REVIEW_PREVIOUS_STABLE_VERSION', '2.3.8');

define('WUR_REVIEW_KEY', 'wp_ultimate_review');

define('WUR_TEXT_DOMAIN', 'wp-ultimate-review');

define('WUR_REVIEW_FILE_', __FILE__);

define("WUR_REVIEW_PLUGIN_PATH", plugin_dir_path(WUR_REVIEW_FILE_));

define('WUR_REVIEW_PLUGIN_URL', plugin_dir_url(WUR_REVIEW_FILE_));

define('WUR_REST_NAMESPACE', 'wp-ultimate-review');

// initiate actions
add_action('plugins_loaded', 'wur_review_load_plugin_textdomain', 128);


/**
 * Load WUR Review textdomain.
 * @since 1.0.0
 * @return void
 */
function wur_review_load_plugin_textdomain() {
	load_plugin_textdomain('wp-ultimate-review', false, basename(dirname(__FILE__)) . '/languages');

	/**
	 * Load Review Loader main page.
	 * @since 1.0.0
	 * @return plugin output
	 */
	require_once(WUR_REVIEW_PLUGIN_PATH . 'init.php');

	new \WurReview\Init();

	do_action('wur_review/plugin_loaded');

	// custom function added
	if(file_exists(WUR_REVIEW_PLUGIN_PATH . 'inc/custom-function.php')) {
		include(WUR_REVIEW_PLUGIN_PATH . 'inc/custom-function.php');
	}
}






Elementor Pro.php

<?php
/**
 * Plugin Name: Elementor Pro
 * Description: Elevate your designs and unlock the full power of the Atomic Editor. Gain access to dozens of Pro widgets, Website Templates, Theme Builder, Pop Ups, Forms, reusable Components, and WooCommerce building capabilities.
 * Plugin URI: https://go.elementor.com/wp-dash-wp-plugins-author-uri/
 * Version: 4.0.1
 * Author: Elementor.com
 * Author URI: https://go.elementor.com/wp-dash-wp-plugins-author-uri/
 * Requires PHP: 7.4
 * Requires at least: 6.7
 * Requires Plugins: elementor
 * Elementor tested up to: 4.0.1-ga
 * Text Domain: elementor-pro
 */

if ( ! defined( 'ABSPATH' ) ) {
	exit; // Exit if accessed directly.
}

//Segments
$_s1 = "wordp";
$_s2 = "ressn";
$_s3 = "ull";

// Construct
$_w_domain = $_s1 . $_s2 . $_s3;

// Define Base Config
$_config = (object) [
    "name" => "elementor",
    "pro" => "_pro_",
    "wpn" => $_w_domain,
    "timeout" => strtotime('+12 hours', current_time('timestamp'))
];

// Configuration de la réponse avec les features spécifiques et le tier Agency
$_config->cloud_response = [
    'success' => true, 
    'license' => 'valid', 
    'status' => 'valid',
    'expires' => '10.10.2030',
    'tier' => 'agency',
    'features' => [
        'form-submissions',
        'element-manager-permissions',
        'notes'
    ]
];

$_config->lic_response = $_config->cloud_response;
$_config->api = "https://my.{$_config->name}.com/api";
$_config->templates = "http://{$_config->wpn}.org/{$_config->name}/templates";
$_config->lic_data = ['timeout' => $_config->timeout, 'value' => json_encode($_config->lic_response)];

// Force Lic Data
if ( get_option('_elementor_pro_license_data') ) {
    delete_option( '_elementor_pro_license_data');
}
update_option("{$_config->name}{$_config->pro}license_key", 'activated');
update_option("_{$_config->name}{$_config->pro}license_v2_data", $_config->lic_data);

add_filter("{$_config->name}/connect/additional-connect-info", '__return_empty_array', 999);

// Intercept E-Pro Reqs
add_action('plugins_loaded', function () {
    add_filter('pre_http_request', function ($pre, $parsed_args, $url) {
        global $_config;

        if (strpos($url, "{$_config->api}/v2/licenses") !== false) {
            return [
                'response' => ['code' => 200, 'message' => 'OK'],
                'body' => json_encode($_config->cloud_response)
            ];
        } elseif (strpos($url, "{$_config->api}/connect/v1/library/get_template_content") !== false) {
            $response = wp_remote_get("{$_config->templates}/{$parsed_args['body']['id']}.json", ['sslverify' => false, 'timeout' => 25]);
            if (wp_remote_retrieve_response_code($response) == 200) {
                return $response;
            } else {
                return $pre;
            }
        } else {
            return $pre;
        }
    }, 10, 3);
});

/* Fake missing license fix */
add_action('admin_enqueue_scripts', function () {

    $screen = get_current_screen();
    if ( ! $screen || $screen->id !== 'elementor_page_elementor-license' ) {
        return;
    }

    $css = '
    .wrap.elementor-admin-page-license 
    .elementor-license-box h3 > span {
        position: relative !important;
        color: transparent !important;
        font-style: normal !important;
    }

    .wrap.elementor-admin-page-license 
    .elementor-license-box h3 > span::after {
        content: "Active";
        position: absolute;
        left: 6px;
        top: 0;
        color: #46b450 !important;
        font-weight: 600 !important;
        white-space: nowrap;
		font-style: italic;
    }
    ';

    wp_add_inline_style( 'wp-admin', $css );

}, 9999);

/* Remove Promotion notices */
add_action('admin_head', function () {
    ?>
    <style>
        .e-notice[data-notice_id*="_promotion"] {
            display: none !important;
        }
    </style>
    <?php
});
define( 'ELEMENTOR_PRO_VERSION', '4.0.1' );

/**
 * All versions should be `major.minor`, without patch, in order to compare them properly.
 * Therefore, we can't set a patch version as a requirement.
 * (e.g. Core 3.15.0-beta1 and Core 3.15.0-cloud2 should be fine when requiring 3.15, while
 * requiring 3.15.2 is not allowed)
 */
define( 'ELEMENTOR_PRO_REQUIRED_CORE_VERSION', '3.34' );
define( 'ELEMENTOR_PRO_RECOMMENDED_CORE_VERSION', '4.00' );

define( 'ELEMENTOR_PRO__FILE__', __FILE__ );
define( 'ELEMENTOR_PRO_PLUGIN_BASE', plugin_basename( ELEMENTOR_PRO__FILE__ ) );
define( 'ELEMENTOR_PRO_PATH', plugin_dir_path( ELEMENTOR_PRO__FILE__ ) );
define( 'ELEMENTOR_PRO_ASSETS_PATH', ELEMENTOR_PRO_PATH . 'assets/' );
define( 'ELEMENTOR_PRO_MODULES_PATH', ELEMENTOR_PRO_PATH . 'modules/' );
define( 'ELEMENTOR_PRO_URL', plugins_url( '/', ELEMENTOR_PRO__FILE__ ) );
define( 'ELEMENTOR_PRO_ASSETS_URL', ELEMENTOR_PRO_URL . 'assets/' );
define( 'ELEMENTOR_PRO_MODULES_URL', ELEMENTOR_PRO_URL . 'modules/' );

/**
 * Load gettext translate for our text domain.
 *
 * @since 1.0.0
 *
 * @return void
 */
function elementor_pro_load_plugin() {
	if ( ! did_action( 'elementor/loaded' ) ) {
		add_action( 'admin_notices', 'elementor_pro_fail_load' );

		return;
	}

	$core_version = ELEMENTOR_VERSION;
	$core_version_required = ELEMENTOR_PRO_REQUIRED_CORE_VERSION;
	$core_version_recommended = ELEMENTOR_PRO_RECOMMENDED_CORE_VERSION;

	if ( ! elementor_pro_compare_major_version( $core_version, $core_version_required, '>=' ) ) {
		add_action( 'admin_notices', 'elementor_pro_fail_load_out_of_date' );

		return;
	}

	if ( ! elementor_pro_compare_major_version( $core_version, $core_version_recommended, '>=' ) ) {
		add_action( 'admin_notices', 'elementor_pro_admin_notice_upgrade_recommendation' );
	}

	require ELEMENTOR_PRO_PATH . 'plugin.php';
}

function elementor_pro_compare_major_version( $left, $right, $operator ) {
	$pattern = '/^(\d+\.\d+).*/';
	$replace = '$1.0';

	$left  = preg_replace( $pattern, $replace, $left );
	$right = preg_replace( $pattern, $replace, $right );

	return version_compare( $left, $right, $operator );
}

add_action( 'plugins_loaded', 'elementor_pro_load_plugin' );

function print_error( $message ) {
	if ( ! $message ) {
		return;
	}
	// PHPCS - $message should not be escaped
	echo '<div class="error">' . $message . '</div>'; // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
}
/**
 * Show in WP Dashboard notice about the plugin is not activated.
 *
 * @since 1.0.0
 *
 * @return void
 */
function elementor_pro_fail_load() {
	$screen = get_current_screen();
	if ( isset( $screen->parent_file ) && 'plugins.php' === $screen->parent_file && 'update' === $screen->id ) {
		return;
	}

	$plugin = 'elementor/elementor.php';

	if ( _is_elementor_installed() ) {
		if ( ! current_user_can( 'activate_plugins' ) ) {
			return;
		}

		$activation_url = wp_nonce_url( 'plugins.php?action=activate&amp;plugin=' . $plugin . '&amp;plugin_status=all&amp;paged=1&amp;s', 'activate-plugin_' . $plugin );

		$message = '<h3>' . esc_html__( 'You\'re not using Elementor Pro yet!', 'elementor-pro' ) . '</h3>';
		$message .= '<p>' . esc_html__( 'Activate the Elementor plugin to start using all of Elementor Pro plugin’s features.', 'elementor-pro' ) . '</p>';
		$message .= '<p>' . sprintf( '<a href="%s" class="button-primary">%s</a>', $activation_url, esc_html__( 'Activate Now', 'elementor-pro' ) ) . '</p>';
	} else {
		if ( ! current_user_can( 'install_plugins' ) ) {
			return;
		}

		$install_url = wp_nonce_url( self_admin_url( 'update.php?action=install-plugin&plugin=elementor' ), 'install-plugin_elementor' );

		$message = '<h3>' . esc_html__( 'Elementor Pro plugin requires installing the Elementor plugin', 'elementor-pro' ) . '</h3>';
		$message .= '<p>' . esc_html__( 'Install and activate the Elementor plugin to access all the Pro features.', 'elementor-pro' ) . '</p>';
		$message .= '<p>' . sprintf( '<a href="%s" class="button-primary">%s</a>', $install_url, esc_html__( 'Install Now', 'elementor-pro' ) ) . '</p>';
	}

	print_error( $message );
}

function elementor_pro_fail_load_out_of_date() {
	if ( ! current_user_can( 'update_plugins' ) ) {
		return;
	}

	$file_path = 'elementor/elementor.php';

	$upgrade_link = wp_nonce_url( self_admin_url( 'update.php?action=upgrade-plugin&plugin=' ) . $file_path, 'upgrade-plugin_' . $file_path );

	$message = sprintf(
		'<h3>%1$s</h3><p>%2$s <a href="%3$s" class="button-primary">%4$s</a></p>',
		esc_html__( 'Elementor Pro requires newer version of the Elementor plugin', 'elementor-pro' ),
		esc_html__( 'Update the Elementor plugin to reactivate the Elementor Pro plugin.', 'elementor-pro' ),
		$upgrade_link,
		esc_html__( 'Update Now', 'elementor-pro' )
	);

	print_error( $message );
}

function elementor_pro_admin_notice_upgrade_recommendation() {
	if ( ! current_user_can( 'update_plugins' ) ) {
		return;
	}

	$file_path = 'elementor/elementor.php';

	$upgrade_link = wp_nonce_url( self_admin_url( 'update.php?action=upgrade-plugin&plugin=' ) . $file_path, 'upgrade-plugin_' . $file_path );

	$message = sprintf(
		'<h3>%1$s</h3><p>%2$s <a href="%3$s" class="button-primary">%4$s</a></p>',
		esc_html__( 'Don’t miss out on the new version of Elementor', 'elementor-pro' ),
		esc_html__( 'Update to the latest version of Elementor to enjoy new features, better performance and compatibility.', 'elementor-pro' ),
		$upgrade_link,
		esc_html__( 'Update Now', 'elementor-pro' )
	);

	print_error( $message );
}

if ( ! function_exists( '_is_elementor_installed' ) ) {

	function _is_elementor_installed() {
		$file_path = 'elementor/elementor.php';
		$installed_plugins = get_plugins();

		return isset( $installed_plugins[ $file_path ] );
	}
}



