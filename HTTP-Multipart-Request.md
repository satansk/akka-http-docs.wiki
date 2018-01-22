一般用于浏览器、HTTP 客户端向服务端 **发送文件**。

`Content-Type: multipart`

```scala
import akka.http.scaladsl.model.{ContentTypes, HttpEntity, Multipart, StatusCodes}
import akka.http.scaladsl.server.Directives._
import akka.http.scaladsl.server.Route
import akka.http.scaladsl.testkit.ScalatestRouteTest
import akka.stream.scaladsl.Framing
import akka.util.ByteString
import org.scalatest.{Matchers, WordSpec}

import scala.concurrent.Future

class FileUploadSpec extends WordSpec with Matchers with ScalatestRouteTest {

  val route: Route =
    extractRequestContext { ctx =>
      implicit val materializer = ctx.materializer
      implicit val ec = ctx.executionContext

      fileUpload("csv") {
        case (fileInfo, byteSource) =>

          println(fileInfo)

          val sumF: Future[Int] =
            byteSource.via(Framing.delimiter(ByteString("\n"), 1024))
              .mapConcat(_.utf8String.split(",").toVector)
              .map(_.toInt)
              .runFold(0) { (acc, n) => acc + n }

          onSuccess(sumF) { sum => complete(s"sum = $sum") }
      }
    }

  val multipartForm =
    Multipart.FormData(
      Multipart.FormData.BodyPart.Strict(
        "csv",
        HttpEntity(ContentTypes.`text/plain(UTF-8)`, "2,3,5\n7,11,13,17,23\n29,31,37\n"),
        Map("filename" -> "client_file.csv")))

  Post("/", multipartForm) ~> route ~> check {
    status shouldEqual StatusCodes.OK
    responseAs[String] shouldEqual "sum = 178"
  }

}
```
