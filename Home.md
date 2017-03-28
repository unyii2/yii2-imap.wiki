## Accessing in console command with config in config/web.php

 /basic/commands/MailboxController.php

<pre>
 <?php
    /**
     * @link http://www.yiiframework.com/
     * @copyright Copyright (c) 2008 Yii Software LLC
     * @license http://www.yiiframework.com/license/
     */
    
    namespace app\commands;
    
    use yii\console\Controller;
    use Yii;
    
    
    /**
     * This command echoes the first argument that you have entered.
     *
     * This command is provided as an example for you to learn how to create console commands.
     *
     * @author Qiang Xue <qiang.xue@gmail.com>
     * @since 2.0
     */
    class MailboxController extends Controller
    {
    
        public function actionGetMessages($message = '')
        {
            $mailbox = new \unyii2\imap\Mailbox( yii::$app->imap->connection ) ;
            $mailIds = $mailbox->searchMailBox( 'UNSEEN' ) ;
    
            foreach( $mailIds as $mailId ) {
                $mail = $mailbox->getMail( $mailId ) ;
                $mailbox->readMailParts = false;
                $mail = $mailbox->getMailParts( $mail ) ;
                $attachments = $mail->getAttachments();
            }
        }
    }
</pre>